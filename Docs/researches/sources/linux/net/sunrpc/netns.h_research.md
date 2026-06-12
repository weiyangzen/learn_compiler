# Research: sources/linux/net/sunrpc/netns.h

## Purpose
This header defines the per-network-namespace state block used by the SunRPC subsystem. It centralizes procfs roots, auth caches, pipefs state, RPC client lists, rpcbind clients, and GSS proxy state under `struct sunrpc_net`.

## Important APIs/Data Structures
- `struct sunrpc_net` is the primary data structure stored in the kernel net namespace generic area.
- Cache fields include `ip_map_cache`, `unix_gid_cache`, `rsc_cache`, and `rsi_cache`.
- Pipefs fields include `pipefs_sb`, `gssd_dummy`, `pipefs_sb_lock`, `pipe_version`, and `pipe_users`.
- Client tracking uses `all_clients` protected by `rpc_client_lock`.
- Rpcbind tracking uses `rpcb_local_clnt`, `rpcb_local_clnt4`, `rpcb_clnt_lock`, `rpcb_users`, and `rpcb_is_af_local`.
- GSS proxy state uses `gssp_lock`, `gssp_clnt`, `use_gss_proxy`, `use_gssp_proc`, and `gss_krb5_enctypes`.
- `sunrpc_net_id` is the generic net namespace ID used with `net_generic()`.

## Control Flow
- The header has no executable flow, but it defines fields initialized and destroyed by SunRPC per-net lifecycle code.
- Callers retrieve the structure with `net_generic(net, sunrpc_net_id)` and then access the relevant per-net cache, client list, or GSS proxy field.
- Declared helpers `ip_map_cache_create()` and `ip_map_cache_destroy()` participate in netns cache lifecycle.

## Dependencies
- Includes net namespace generic support from `<net/net_namespace.h>` and `<net/netns/generic.h>`.
- Forward-declares `struct cache_detail` to avoid pulling cache internals into every user.
- Referenced by `clnt.c`, `cache.c`, `svcauth_gss.c`, `debugfs.c`, rpcbind, pipefs, and auth cache modules.

## Integration Points
- `clnt.c` uses `all_clients` for client registration, pipefs notifier handling, and debug task dumps.
- `cache.c` uses `proc_net_rpc` for per-net cache procfs directories.
- `svcauth_gss.c` stores `rsi_cache`, `rsc_cache`, and gssproxy proc entries here.
- rpc_pipefs and rpcbind code share the pipefs and rpcbind fields to provide namespace-local RPC infrastructure.

## Risks
- This structure is a cross-module contract; field lifetime must match per-net init/exit order.
- Locks are field-specific, so consumers must use the correct mutex or spinlock for the state they touch.
- GSS proxy state is per-net; code that assumes global proxy configuration can behave incorrectly in containers or separate net namespaces.
- Adding fields affects initialization requirements even though this header does not show the init code.

## Test/Build Signals
- Build coverage comes from all SunRPC modules that include this header.
- Runtime tests should create and destroy network namespaces while mounting NFS, using rpcbind, and exercising GSS authentication.
- Leak and lockdep checks are useful around namespace teardown because many fields point to caches, clients, proc entries, or pipefs objects.
