# Research: sources/linux/fs/nfsd/nfssvc.c

## Purpose
`nfssvc.c` is the central NFSD service runtime. It defines the NFS/ACL/localio SUNRPC program tables, manages protocol-version enablement, creates and destroys `svc_serv` instances, starts per-net resources, manages worker thread pools, implements the NFSD kernel thread loop, and dispatches decoded RPC requests through the duplicate reply cache.

## Important APIs/Data Structures
- Global `nfsd_mutex` protects `nn->nfsd_serv`, listener lists, and startup-time configuration.
- `nfsd_programs[]` registers NFS, optional NFS ACL, and optional localio programs.
- Version helpers: `nfsd_support_version`, `nfsd_vers`, `nfsd_minorversion`, and `nfsd_reset_versions`.
- Service lifecycle: `nfsd_create_serv`, `nfsd_svc`, `nfsd_destroy_serv`, `nfsd_shutdown_threads`, `nfsd_startup_net`, and `nfsd_shutdown_net`.
- Thread helpers: `nfsd_nrthreads`, `nfsd_nrpools`, `nfsd_get_nrthreads`, `nfsd_set_nrthreads`, and kernel thread function `nfsd`.
- Dispatch entry point: `nfsd_dispatch`.
- Write verifier helpers: `nfsd_reset_write_verifier` and `nfsd_copy_write_verifier`.

## Control Flow
Administrative setup calls `nfsd_create_serv` under `nfsd_mutex`. This initializes per-net refcounts, chooses a default max block size if needed, resets enabled versions, creates a pooled SUNRPC service, binds rpcbind state, stores `nn->nfsd_serv`, registers address notifiers, and generates a write verifier.

`nfsd_svc` sets the server scope name, creates the service, starts per-net resources through `nfsd_startup_net`, applies requested thread counts, and destroys the service if no threads remain. Startup initializes global file cache/state once, verifies listeners exist, starts lockd for v2/v3, starts per-net filecache/reply-cache/v4 state, and marks the namespace up. Shutdown kills per-net refs, flushes exports, stops v4 state, reply cache, filecache, lockd, and generic resources.

Worker threads run `nfsd`: initialize request context, set umask to zero, store thread-local dispatch data, loop on `svc_recv`, dynamically shrink on timeouts above minimum thread count, dynamically spawn when the pool is busy and below max, and dispose pending filecache items.

`nfsd_dispatch` decodes request arguments, marks live request fields stable with `rq_status_counter`, checks the duplicate reply cache, calls the procedure function, encodes the reply, marks request fields inactive, and updates the cache. Decode errors, cache drops, explicit drop-me results, and encode failures take separate exits.

## Dependencies
- SUNRPC service core, pools, transports, rpcbind, stats, duplicate reply cache, and XDR streams.
- NFSD filecache, export cache, v4 state, net namespace, VFS, and trace subsystems.
- Lockd for v2/v3 locking, network address notifiers for aging temporary transports, optional IPv6 and localio.
- `nfsctl.c` and netlink handlers call most lifecycle and thread APIs.

## Integration Points
- `nfsd_programs[]` is referenced by stats setup and SUNRPC service creation.
- `nfsproc.c`, NFSv3, NFSv4, ACL, and localio version objects plug into the version tables consumed here.
- `nfsctl.c` uses thread/version/listener APIs and reads `nfsd_th_cnt`.
- `stats.c` displays `nfsd_th_cnt` and service stats initialized here.
- `nfsctl.c` rpc-status dump relies on dispatch's `rq_status_counter` stable/unstable transitions.

## Risks
- Locking is broad and subtle: `nfsd_mutex`, notifier spinlock, per-pool state, and per-net refs must be ordered carefully.
- Service creation can happen via listeners without starting threads; teardown handles partially initialized services.
- Dynamic thread scaling must avoid races with explicit admin pool changes.
- Duplicate reply cache update paths must match decode, execution, drop, and encode outcomes to prevent incorrect replay behavior.
- Version mismatch reporting must reflect enabled, not merely compiled, versions.

## Test/Build Signals
- Build matrix should cover v2 disabled/enabled, v4 disabled/enabled, ACL programs, IPv6, localio, and lockd dependencies.
- Runtime tests should cover service startup with no listeners, listener-plus-thread startup, pool resizing, dynamic thread growth/shrink, version mismatch responses, duplicate replay cache behavior, and clean namespace teardown.
- Concurrency tests should monitor `rq_status_counter` stability through rpc-status netlink dumps while load is active.
