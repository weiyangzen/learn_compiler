# Research: sources/linux/fs/nfsd/netns.h

## Purpose
`netns.h` defines the per-network-namespace NFSD state container and related helper declarations.

## Important APIs/Data Structures
- `struct nfsd_net` is the central per-net namespace object for export caches, idmapping caches, NFSv4 client/session/delegation state, duplicate reply cache, service stats, filecache disposal, localio clients, server-to-server copy state, write verifier, enabled protocol versions, and shutdown/refcount coordination.
- Stats enum values define per-net NFSD counters, including duplicate reply cache, stale filehandle, I/O byte, and optional NFSv4 operation counters.
- Hash size macros define NFSv4 client and session lookup table sizing.
- Helper declarations include `nfsd_net_try_get()`, `nfsd_net_put()`, `nfsd_copy_write_verifier()`, and `nfsd_reset_write_verifier()`.
- `nfsd_netns_ready(nn)` checks whether session tables were initialized.

## Control Flow
This header does not implement runtime behavior. It lays out state that is initialized and consumed by NFSD service startup, NFSv4 state management, export/idmap/cache subsystems, netlink management, and shutdown paths.

## Dependencies
- Network namespace generic storage, file locks, NFSv4 constants, per-CPU counters, percpu refcounts, siphash, and SunRPC stats.
- Optional `CONFIG_NFS_LOCALIO` fields for local clients.

## Integration Points
- Almost every NFSD subsystem reaches per-net state via `net_generic(net, nfsd_net_id)`.
- Export and expkey caches from `export.c`, filecache disposal from `filecache.c`, localio client lists from `localio.c`, and NFSv4 state recovery all store state here.
- Write verifier helpers interact with NFSv3 write/commit and filecache writeback error handling.

## Risks
- The object mixes many subsystem lifetimes; initialization and teardown order are critical.
- Several comments identify lock ownership for lists and hash tables; violating those lock domains risks state corruption.
- `nfsd_serv` is a macro over `nfsd_info.serv`, so pointer lifetime must be understood during shutdown.
- Optional fields under configuration guards require matching build guards in users.

## Test/Build Signals
- Build matrix should include NFSv4 on/off and localio on/off.
- Runtime signals include successful per-net server start/stop, NFSv4 client recovery, duplicate reply cache stats, filecache disposal, write verifier resets, and netlink operations scoped to namespaces.
