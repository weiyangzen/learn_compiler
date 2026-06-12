# Research: sources/linux/net/sunrpc/svcauth_unix.c

## Purpose
`svcauth_unix.c` implements AUTH_NULL, AUTH_UNIX/AUTH_SYS, and AUTH_TLS server authentication behavior. It also provides the UNIX auth domain type plus per-net caches for IP-address-to-domain mapping and UID-to-supplementary-GID expansion.

## Important APIs/Data Structures
- `struct unix_domain` wraps `struct auth_domain` for UNIX-style domains.
- `struct ip_map` maps a service class and IPv4/IPv6 address to a UNIX auth domain via the `auth.unix.ip` cache.
- `struct unix_gid` maps a UID to a `group_info` via the `auth.unix.gid` cache.
- Built-in `auth_ops` objects are `svcauth_null`, `svcauth_tls`, and `svcauth_unix`.
- Exported APIs include `unix_domain_find`, `svcauth_unix_purge`, and `svcauth_unix_set_client`.
- Per-net cache lifecycle APIs include `ip_map_cache_create/destroy` and `unix_gid_cache_create/destroy`.

## Control Flow
`unix_domain_find` finds or creates a UNIX auth domain by name using the generic auth domain table. Domain release is RCU deferred so cached readers can finish.

The IP cache handles upcalls through `sunrpc_cache_pipe_upcall`, parses user-space updates of `class ip expiry domain`, converts IPv4 to IPv4-mapped IPv6 addresses, records either a domain or a negative entry, and can display entries through seq output. `svcauth_unix_set_client` looks up or reuses the transport's cached IP map, handles `cache_check` results by denying, dropping, closing, or assigning `rq_client`, then optionally replaces the credential group list with a full group list from the UID cache.

The GID cache handles user-space updates of `uid expiry Ngid gid...`, allocates/sorts a `group_info`, and lets `unix_gid_find` return full supplemental groups or request deferral.

Flavor accept methods validate request credentials and verifiers. AUTH_NULL assigns invalid uid/gid with an empty group list. AUTH_TLS only accepts NULL procedures, optionally starts a transport handshake by setting `XPT_HANDSHAKE` and queuing the xprt, and returns a STARTTLS verifier when possible. AUTH_UNIX decodes machinename, uid, gid, supplementary groups, validates group count, and emits a NULL verifier.

## Dependencies
The file depends on server auth interfaces, SunRPC cache infrastructure, XDR stream helpers, address parsing/formatting, user namespace ID conversion, group allocation/sorting, IPv6 helpers, transport flags and enqueueing, and per-net `sunrpc_net` cache pointers.

## Integration Points
- `svcauth.c` dispatches to the `auth_ops` defined here and uses the UNIX domain release callback.
- `svc_xprt.c` releases cached IP map references from transports and handles TLS handshake readiness.
- `sunrpc_syms.c` creates and destroys the IP map and UNIX GID caches for each network namespace.
- `rpc_pipe.c` exposes the cache upcall files used by user space to populate `auth.unix.ip` and `auth.unix.gid`.
- `svc.c` observes `SVC_DROP`, `SVC_CLOSE`, `SVC_DENIED`, and `SVC_OK` statuses returned by these auth paths.

## Risks
- Cache deferral controls request lifetime; `-EAGAIN` maps to drop/defer and `-ETIMEDOUT` maps to connection close in critical paths.
- Transport-level IP map caching must detect expired cache entries and drop references correctly.
- AUTH_UNIX deliberately permits invalid uid/gid values for backward compatibility, so downstream authorization must handle anonymous mapping.
- AUTH_TLS is valid only for procedure 0; accepting it elsewhere would violate the intended handshake flow.
- User-space cache parsers modify the input buffer, enforce newline termination, and must validate lengths and namespace conversions.
- `ip_map_parse` passes a NULL domain through `container_of(dom, ...)` only in the update path where NULL means a negative entry; this is subtle and relies on not dereferencing the derived pointer when NULL.

## Test/Build Signals
- Build signals include auth operation definitions referenced by `svcauth.c`, cache templates, and optional IPv6 handling.
- Runtime signals include cache file creation, user-space cache population, AUTH_NULL and AUTH_UNIX NULL verifier handling, TLS STARTTLS response on capable transports, client domain assignment by IP, and GID cache replacement of short group lists.
- Edge tests should cover negative cache entries, expired cached transport auth, malformed cache updates, overlarge AUTH_UNIX group counts, IPv4-mapped IPv6 matching, TLS on non-NULL procedures, and namespace-specific UID/GID conversion.
