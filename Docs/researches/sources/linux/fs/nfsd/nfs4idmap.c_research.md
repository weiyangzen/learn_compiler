# Research: sources/linux/fs/nfsd/nfs4idmap.c

## Purpose
`nfs4idmap.c` maps NFSv4 owner and group strings to local kernel UID/GID values and maps local IDs back to NFSv4 owner strings for XDR replies. It maintains per-network-namespace SUNRPC caches for both directions and supports the server policy that AUTH_SYS clients can use numeric owner strings when `nfs4_disable_idmapping` is enabled.

## Important APIs and Data Structures
- `nfs4_disable_idmapping` is a module parameter that defaults to true and disables name-based idmapping for `sec=sys` callers when numeric IDs are available.
- `struct ent` is the shared cache entry for both mapping directions. It contains a `cache_head`, id type, numeric id, mapped name, auth/domain name, and RCU cleanup hook.
- `idtoname_cache_template` describes the ID-to-name cache named `nfs4.idtoname`.
- `nametoid_cache_template` describes the name-to-ID cache named `nfs4.nametoid`.
- `idtoname_parse()` and `nametoid_parse()` parse userspace cache downcalls containing auth domain, user/group type, key, expiry, and value or negative marker.
- Exported mapping APIs are `nfsd_map_name_to_uid()`, `nfsd_map_name_to_gid()`, `nfsd4_encode_user()`, and `nfsd4_encode_group()`.

## Control Flow
- `nfsd_idmap_init()` creates and registers the two per-netns caches. Shutdown unregisters and destroys both caches.
- Name-to-ID lookup starts in `nfsd_map_name_to_uid()` or `nfsd_map_name_to_gid()`. The functions reject empty names, warn if NFSv4 request deferral is enabled, and call `do_name_to_id()`.
- `do_name_to_id()` first tries `numeric_name_to_id()` for AUTH_SYS when idmapping is disabled. If that fails, or when stronger RPC auth is in use, it falls through to `idmap_name_to_id()`.
- `idmap_name_to_id()` builds a cache key with name, type, and request auth name, then calls `idmap_lookup()` against `nametoid_cache`. `cache_check()` may trigger an upcall and wait for a userspace idmapper response.
- ID-to-name encoding starts in `nfsd4_encode_user()` or `nfsd4_encode_group()`, converts kernel IDs through `nfsd_user_namespace()`, then calls `encode_name_from_id()`.
- `encode_name_from_id()` emits numeric ASCII IDs for AUTH_SYS when idmapping is disabled; otherwise `idmap_id_to_name()` looks up `idtoname_cache` and XDR-encodes the returned name. Negative ID-to-name lookup falls back to encoding the numeric ID string.
- Userspace idmapper interaction is mediated by SUNRPC cache upcalls. `idtoname_request()` and `nametoid_request()` format requests, while the parse functions install positive or negative cache entries with expiry times.

## Dependencies
- SUNRPC cache infrastructure: `cache_create_net()`, `cache_register_net()`, `sunrpc_cache_lookup_rcu()`, `sunrpc_cache_update()`, `cache_check()`, and `sunrpc_cache_pipe_upcall_timeout()`.
- Request context data from `struct svc_rqst`, including RPC auth flavor, GSS client domain, normal client domain, and cache deferral handle.
- XDR stream encoding for owner strings.
- Kernel ID namespace helpers: `make_kuid()`, `make_kgid()`, `from_kuid_munged()`, `from_kgid_munged()`, and `nfsd_user_namespace()`.

## Integration Points
- NFSv4 XDR decode paths use `nfsd_map_name_to_uid()` and `nfsd_map_name_to_gid()` when decoding owner and group attributes.
- NFSv4 XDR encode paths use `nfsd4_encode_user()` and `nfsd4_encode_group()` when emitting owner and owner_group attributes.
- NFSD network namespace setup and teardown must call `nfsd_idmap_init()` and `nfsd_idmap_shutdown()`.
- The userspace idmapper, traditionally `rpc.idmapd`, services the `nfs4.idtoname` and `nfs4.nametoid` cache channels.

## Risks
- NFSv4 compounds cannot be dropped, so the public name-to-ID functions warn if `RQ_USEDEFERRAL` is set; enabling request deferral here would interact badly with NFSv4.1 slot processing.
- Cache keys include `authname`, so mismatched auth domains can produce surprising mapping failures even for identical owner strings.
- Negative cache entries are valid results and map to `nfserr_badowner` or numeric ID fallback depending on direction.
- `memcpy()` copies fixed-size name arrays after length checks; parser bugs around qword length or termination would affect cache key safety.
- Numeric fallback only applies under AUTH_SYS with `nfs4_disable_idmapping`, so behavior differs by security flavor.

## Test and Build Signals
- Build coverage requires `CONFIG_NFSD` with NFSv4 support and SUNRPC cache support.
- Runtime signals include kernel warnings from `warn_no_idmapd()` when cache upcalls have no listener.
- Tests should cover AUTH_SYS numeric owner decode/encode, GSS name-based idmapping, negative userspace idmap responses, long owner strings returning `nfserr_badowner`, and per-netns cache startup/shutdown.
- NFSv4 attribute encode/decode tests should verify both user and group paths and behavior when `nfs4_disable_idmapping` is toggled.
