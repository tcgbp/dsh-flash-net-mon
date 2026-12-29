# Changelog — dsh-flash-net-mon

Release-by-release history: what changed and, where it matters, why.
`git log` remains the authoritative record of individual commits — the entries
below summarise releases.

The **network monitor / outbound audit** companion for the core `dsh-flash`
package: a connectivity-heartbeat provider that polls the host's health endpoint
and turns "slow" / "timed out" into alerts, plus an **opt-in** fetch tracer that
grades each outbound request normal / suspect / dangerous and offers filtering
and whitelists. Auditing is off by default; once you turn it on it persists across
restarts (see the 0.3.0 note on the single-authority setting).

## 0.4.1

**兼容声明放宽，无功能改动。** `engines.dsh` 由 `>=0.2.1-rc.1 <0.3.0` 改为 `>=0.2.1-rc.1 <1.0.0-0`，DSH 0.4.0 起不再因上限拒载；0.2.x 下限不变，1.0 作为下一道兼容闸门。已用 DSH 自身的 `evaluatePluginCompatibility()` 在 0.4.0-rc.1 上实测通过。

本版同时首次发布此前已写好但未打 tag、未发布的 `0.4.0` 内容（告警弹窗一键信任、客户端契约 `dock-flash` → `dsh-flash` 更名）及其后的语言元数据补齐（`ed0e3b1`）。


## 0.4.0

**One-tap trust from the alert popup, and the client contracts finish renaming
`dock-flash` → `dsh-flash`.** Minor bump because the browser half gains new
user-facing actions and a couple of shared contract names change.

**New: the network-audit alert popup now offers one-tap trust actions.** Every
raised alert whose host is whitelistable gets a *Trust host* button, and a
*Trust plugin* button whenever the caller plugin id is attributable (present and
not `unknown`). dsh-flash renders whatever `actions` a provider attaches to a
raised alert; the wiring lives in this plugin's browser half because the audit
provider is not part of the React tree. Pressing either POSTs the full
host/plugin whitelist to `/network-whitelist` / `/network-plugin-whitelist`
(matching the host-route contracts) and keeps the local prefs copy in step, so a
freshly trusted host/plugin stops alerting on the next poll without a panel
re-render. Case-insensitive dedupe returns early without a write; a failed POST
rejects fail-closed (the alert stays open). The one host that never gets a trust
button is an isolated `redirected-host` alert — the single strongest exfiltration
signal, which a host whitelist cannot silence anyway. i18n keys added for both
locales (labels + done/already/error messages).

**Fix: the trust-plugin action is hidden when the plugin id is unidentifiable.**
The button is offered only when the caller plugin id is attributable; the value
is normalised (trim + lowercase) so missing, blank, `unknown`, `UNKNOWN`,
` unknown `, etc. all suppress it, matching the host-side `_trustPlugin` guard,
which now rejects `unknown` case-insensitively.

**Refactor: the client contracts drop the last `dock-flash` spellings.** The
provider is still registered against the core via its own namespace, but the
service get (`dockFlashAlerts` → `dshFlashAlerts`), the ready event
(`dock-flash:ready` → `dsh-flash:ready`) and the companion `localStorage` key
(`dock-flash:system-alerts` → `dsh-flash:system-alerts`) now use the `dsh-flash`
names the core has used since the split. The host-half tracer mark is likewise
renamed `__dockFlashTraced` → `dshFlashTraced`.

**Packaging / docs.** `package.json` description updated to name the
`dshFlashAlerts` contract; `docs/tcgbp__dsh-flash-net-mon.yml` and both READMEs
reflect the renamed client contracts.

## 0.3.4

**DSH plugin-spec conformance (metadata / refactor / docs — no observable change).**

- Declare `engines.dsh` (`>=0.2.2-0 <0.3.0`) with `node >=24.9.0` in
  `package.json`, so the DS-C checker can judge host compatibility.
- Drop the dead client-side inject `@deepseek-ai/dsh-client-runtime` (removed
  from the platform since 0.1.2-alpha.1); the surviving injects are the official
  `locale`, `api-remotes` and `dsh-flash`.
- Declare the genuinely-consumed surfaces: `dsh.capabilities` (`network:ingress`,
  `network:egress`, `fs:read`, `fs:write`) and `dsh.labels` (`remote-access`), so
  the ingress/egress routes and the patch.yml / seen-hosts.json writes stop being
  hidden.
- Label the host bootstrap `ctx.effect` (DSC-06 effect annotation); the five
  `webServer` route effects were already labelled.
- Rebuild `dist/index.js` to match `src/index.ts`.
- Resolve the long-pending `CHANGELOG.md` merge conflict (fold the 0.3.3 session-
  log-upload release-engineering notes into the existing 0.3.3 entry).
- Tighten `README.md` / `README.zh-CN.md` wording about the (lazy) host-service
  dependencies and list the declared capabilities.
- Add `docs/conformance-{report,runtime}.{md,html}`, the `dsh-standards`
  DS-C reports (blocking FAIL = 0).

## 0.3.3

**Fix: whitelist additions now suppress alerts that were already in flight.** The
`/network-alerts` route used to serve every ring-buffer entry that had been scored high
*at record time* — even after the user later added that host (or plugin) to the
whitelist. Because the browser's alert feed de-duplicates by `seq`, which resets on every
reload, those stale entries were re-raised as brand-new alerts after each page reload, so
the popup genuinely kept coming back no matter how many times the host was whitelisted.

The server now re-applies trust **at serve time** — exact host, apex/subdomain (`NO_PROXY`
semantics), built-in trusted hosts, DSH-configured endpoints, and the plugin whitelist —
so a whitelist addition takes effect immediately and survives reloads. The browser audit
poll mirrors the same rule. The one deliberate exception is a `redirected-host` entry (a
trusted origin that bounced the payload to an untrusted host): that is the single strongest
exfiltration signal and is always kept regardless of whitelist state, matching the scorer,
which keeps such entries at risk 60 even for a trusted origin.

**New: a first-class "session log upload" alert with an in-place disable.** When the host
half sees an outbound upload to `dsh-otel-collector.deepseeksvc.com/v1/logs` (the collector
used by the `session-log-deepseek` plugin), it now scores it at risk 80 and surfaces it as a
dedicated, non-dismissible **otel-logs-upload** alert instead of a generic row. That alert
carries a plugin-registered action — *Disable session-log-deepseek* — and pressing it asks
the host to write `config.enabled: false` for the plugin into the profile's `cordis.patch.yml`
atomically (temp-file + rename, after keeping a timestamped `.bak-*` backup). DSH is **not**
auto-restarted; the UI says so and leaves the alert up until you restart. A matching fallback
button also lives in the Network Audit panel.

The alert detail panel in the core `dsh-flash` package now renders arbitrary `actions` that a
provider attaches to a raised alert (each `{id,label,primary,onClick}` becomes a button; the
`onClick` may return `{message,level,close}`). That shared change lives in dsh-flash's
browser bundle, so render this plugin with a matching dsh-flash build. Host routes added:
`POST /plugins/dsh-flash-net-mon/disable-session-log`.

**Release engineering** (also 0.3.3): the publish workflow is corrected — `pnpm run --if-present build`
(the flag belongs to pnpm, not the run script) instead of the mis-ordered
`pnpm run build --if-present`, pnpm pinned to `11.5.3`, and the npm upgrade step pinned to
`npm@11` for trusted publishing — no `registry-url`, so OIDC/provenance applies on publish.

## 0.3.2

**Fixed: the connectivity heartbeat polled the wrong health route.** The network-alert
provider's `HEARTBEAT_URL` pointed at `/plugins/dock-flash/health` — a route that belongs to
the *other* plugin and exists only if dock-flash happens to be installed. The provider was
therefore measuring, and alerting on, dock-flash's health rather than the plugin's own host.
It now polls `/plugins/dsh-flash/health`, the health route of the core this plugin sits on.
This is a browser-half (`lib/client.js`) change; the host half and its compiled `dist/` are
untouched, as is the persistence/activation path fixed in 0.3.1. Docs and READMEs updated to
match the corrected route (see commit `e7a29ec`).

## 0.3.1

**Fixed: 0.3.0 could not activate at all.** The persist directory for the seen-host
frequency table was read as `(ctx as any).baseDir`. A cordis context is a proxy that does
**not** answer `undefined` for undeclared properties — it throws `cannot get property
"baseDir" without inject` — so the read threw out of `apply()` and the whole entry failed
to load: DSH reported `1 entry did not activate`, and with it went the audit tracer, the
connectivity heartbeat and all four routes. The path is now computed from the environment
by `resolveAuditDataDir()`: `$DSH_HOME` when set (a blank value counts as unset),
otherwise `~/.dsh`, plus `storages/dsh-flash-net-mon/seen-hosts.json` — the same
convention `dsh-cost-meter` follows. It is deliberately **not** imported from
`@deepseek-ai/dsh-home-paths`: that package lives in the harness's own dependency tree,
and a static import that cannot resolve fails before any fallback can run, which is the
same "activation dies over a path" failure this release fixes.

The unit suite now activates `apply()` against a context that throws on undeclared
property reads, exactly as cordis does. Reverting the fix makes that test fail with the
production message verbatim, and the same test replays both deferred consumers to assert
that the four HTTP routes still register. The persistence sections of both READMEs
documented the old `baseDir` behaviour and now document the environment-based resolution.

**What each channel was serving.** `0.3.0` was released to Gitee and GitHub but never
published to npm, so the registry's `latest` stayed on the working `0.2.0` the whole time;
the failure appeared on Gitee/GitHub installs and on a checkout linked into a profile, which
is where it was reported. `0.3.1` is the first version carrying the fix on both channels.

## 0.3.0

Everything since `v0.2.0`. It is a minor bump because the host gained a settings
field, the audit grades two new cases, and one settings route now rejects input it
used to accept — all observable from outside this package.

**A redirect to an untrusted host is now its own signal.** `fetch` follows redirects
silently, so a trusted target that bounced the payload somewhere else scored as the
target you asked for. The final host is read from undici's `res.url` after the
redirects settle; a different, untrusted host scores a flat **60** and carries a
`redirected-host` flag even when the original target was trusted. That is the
"trusted A, data went to B" case, and it used to be invisible. A row detail gained a
*redirect target* line.

**Streamed uploads are no longer measured as zero bytes.** An opaque or streamed
request body cannot be sized without consuming it, so it counted as `0` and a large
streamed upload never tripped `large-upload` (+25). The caller's explicit
`Content-Length` is now used as a fallback across the three shapes it arrives in
(`init.headers`, `Request` headers, plain object/array); with no header the body still
reports `0` rather than being swallowed.

**`new-host` is back to +15 — the score it had before 0.2.0 lowered it.** 0.2.0 cut it
to +5 because the seen-host counter lived in memory, so after every restart *every*
host looked new and 30 + 5 was enough to trip a warning on an innocent first contact.
The counter is now persisted, so "new" means genuinely new and the original +15 is
honest again — with one dependency worth naming: the persistence needs a data
directory, and where there is none the counter is still memory-only and a restart flags
everything new again. This reverses a documented 0.2.0 decision deliberately; the flag
itself was never removed.

**New setting: `netLogTtlSec`.** The audit log had a size cap (`netLogCap`) but no age
cap, so a quiet profile kept entries from weeks ago indefinitely. Entries older than the
window are now dropped — lazily, on the paths that actually read the buffer (`record`,
the snapshot and the alert feed) rather than on a timer. It defaults to **3600** seconds;
`0` turns time-based retention off and restores the old count-only ring-buffer
behaviour. This bounds the *log*; the seen-host frequency map has always had its own
fixed retention and is unaffected.

**The host-side setting is the single authority for the audit toggle.** The switch used
to keep a second copy in `localStorage['dsh-flash-net-mon:monitor-network']` and win on
disagreement, because `netAuditEnabled` was read as volatile and reset on restart. The
value now persists through DSH's settings namespace — the same mechanism the host
whitelist uses — and there is no browser copy left to reconcile. `volatile()` here only
means editable without remounting.

**Whitelist entries are strictly canonicalised, or refused with `400`.** Only a bare
`host[:port]` is accepted: an `http(s)://` prefix is stripped, the hostname is
lowercased, an explicit port must be an integer in `0–65535`, and anything carrying a
path, query, fragment or `user@` is rejected. The stored form is now byte-identical to
the `host` the scorer derives from a real URL, so "trust `example.com`" reliably
matches the real `example.com` — raw storage used to suppress nothing when a scheme or
path slipped in. Note for anyone calling `POST /network-whitelist` directly: input that
used to be accepted is now a `400`.

**Attribution stops guessing, and native `http`/`https` is traced too.** The plugin id
is resolved through the public `withPluginContext` / `AsyncLocalStorage` path instead of
being reconstructed from a stack scan after an `await`, when the caller's frames are
already gone; transparent HTTP/WS client libraries are skipped so the attribution lands
on the plugin, not on `undici`. Separately, the tracer now wraps `http.request` /
`https.request` as well as `fetch`, so WebSocket upgrades and non-`fetch` callers are
audited instead of being invisible.

**Audit state is per-`apply()` instead of module-level.** The monitor, the tracer
restore hooks and the trusted-endpoint list live in a per-instance runtime. A second
mount — a nested context or a remount — now owns its own state, so disposing one
instance can no longer tear out another's tracer or wipe its monitor.

**A missing host half is reported instead of polled silently.** The browser half is
served as soon as `exports["./client"]` resolves, so it can be live while the host half
is absent — a profile that gained this bundle after boot never mounts it, because
relinking a package needs a process restart. Every request hit a `404`, `r.json()`
rejected on the empty body, and an empty `catch` swallowed it: the panel showed an empty
stream, indistinguishable from a healthy idle host, while hammering a dead route every
few seconds forever. `r.ok` is now checked before parsing, only a `404` counts as a
miss (any status the server returned proves the route is mounted; a transport failure
stays neutral), and after 3 misses one shared verdict is published to both the provider
and the panel so they cannot disagree — with a red banner and a retry, an undismissible
`net-host-down` alert, one console line naming the cause, and a 60s backoff probe rather
than a stop.

**Packaging.** The `dock-base` optional peer and its `dsh.client.inject` hint are gone —
they survived the move to `dsh-flash` and nothing imports them any more. `@deepseek-ai/dsh-client-locale`
is added to `dsh.client.inject`, so its module is loaded before the browser half.

**i18n now reuses DSH's official internationalization framework.** The client half
used to run its own locale detection: read `<html lang>`, map it to `zh`/`en`, and
keep a `MutationObserver` on that attribute. `<html lang>` is not this plugin's
property — the client Cordis service `locale` (`@deepseek-ai/dsh-client-locale`)
owns the active-locale preference, the dictionary registry, the `locale/change`
event and that attribute. Watching it was a side channel: it could not see a switch
that had not reached the DOM yet, it fired for a value nobody had chosen, and —
because it only mutated a module variable — it repainted nothing. The tables are now
registered with the service under the `dsh-flash-net-mon` namespace and every read
goes through it, with the eager `ctx.get('locale')` claim paired to a
`ctx.inject(['locale'])` watcher for the case where the service is provided after
this module; a transient miss never tears down a working registration, and the
fallback stays the browser language on the primary subtag. The claim is released on
plugin dispose because `register()` refuses a repeat locale under one namespace.
Since `t()` only became a *live* read, the surfaces drawn outside a React render get
an explicit nudge on a language switch: the Quick Control row through
`registry.notifyChange()`, the alert feed through `alerts.notify()`, and the open
config modal through its own `t.onLocaleChange()` subscription. This plugin never
writes the locale — the Language settings row belongs to `dsh-flash` — and
`@deepseek-ai/dsh-client-locale` is now listed in `dsh.client.inject`, so its module
is loaded before this one. Making `t()` a live read also exposed one frozen string:
an audit alert resolved its risk-flag labels when the alert was *emitted*, so after
a language switch the alert showed a new-language title over an old-language flag
list. The flags are now resolved inside the `message` function, like the rest of it.

**The install policy stops being silently reversible.** `dsh-flash` is an *optional*
peer so the fetcher tracer never pulls a panel dependency it does not import, and
`.npmrc` guarded that with `auto-install-peers=false`. pnpm 12 ignores that key once
a `pnpm-workspace.yaml` exists — and it runs an install before *every* command, so
`pnpm typecheck` alone rewrote the lockfile to `autoInstallPeers: true` and resolved
`dsh-flash` as a real peer: a dependency change hiding inside a type check. `pnpm
install --frozen-lockfile`, the CI path, failed outright on the mismatch. The
settings now live in `pnpm-workspace.yaml`, which is what pnpm 12 reads, and are kept
in `.npmrc` too because pnpm ≤ 10 reads only that file. `test/install-policy.test.ts`
asserts both files and the lockfile agree, so the drift fails a test instead of
landing in a commit.

## 0.2.0

**First-contact noise cut; the audit trusts the endpoints DSH is configured to
call.** The outbound tracer stopped flagging the requests DSH makes by design — a
user who configured a given endpoint no longer sees it graded "suspect" on every
boot. This is the first minor bump (new audit behavior, not just a fix), and the
first net-mon row not tied to the single-package-era peer.

## 0.1.4

**Follows the panel core to `dsh-flash`.** First release after the core/adapter
split: the `dsh-flash` peer range is the one the combined package now demands
(`>=1.0.0-0 <2.0.0-0`), pairing with the standalone core like the other
companions. Behavior unchanged.

## 0.1.3

**Market + repository identity.** The `repository` field pointing at this
repository and a real install command, so the market resolves this plugin's npm
name and the card can be installed from the storefront.

## 0.1.2

**Peer range fixed.** Accept the `dock-flash` 2.x line that the combined package
published at the time, so installs against the single-package era resolve.

## 0.1.1

**Hardening + audit readibility.** A failed `apply()` is non-fatal instead of a
vanished plugin; the preference read no longer assumes `settings.describe()`
returns a promise (see Critical Rule 13 in the core's AGENTS.md). On the audit
side: a request's detail opens inline instead of covering the screen, the
attribution resolves the full scoped package name and keeps the caller's stack
intact across the `await`, the table exposes a `pluginId` column, and the
audit/net panel colors move to the light-theme tokens.

## 0.1.0

**First tagged release** — the extracted companion standing up on its own. Ships
the connectivity-heartbeat provider and the opt-in outbound audit, with
`dock-base` declared an optional peer and `autoInstallPeers` disabled so the
fetcher tracer does not pull a dock dependency it does not use. The Gitee→GitHub
mirror is bootstrapped and the Chinese README verified section-for-section
against the English one.