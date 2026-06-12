# Research: sources/linux/fs/nfsd/stats.c

## Purpose
`stats.c` exposes NFSD per-network-namespace statistics through `/proc/net/rpc/nfsd`. It formats reply-cache, filehandle, I/O, thread, generic RPC, and optional NFSv4 operation counters for userspace monitoring.

## Important APIs/Data Structures
- `nfsd_show` is the seq_file show callback for the proc entry.
- `DEFINE_PROC_SHOW_ATTRIBUTE(nfsd)` builds the proc operations used by SUNRPC proc registration.
- `nfsd_proc_stat_init` registers the proc stats entry for a network namespace.
- `nfsd_proc_stat_shutdown` unregisters the `nfsd` proc stats entry.
- Counters are read from `nn->counter[]` using `percpu_counter_sum_positive`.

## Control Flow
When userspace reads `/proc/net/rpc/nfsd`, `nfsd_show` obtains the namespace from proc inode data, retrieves `struct nfsd_net`, prints legacy-compatible lines for reply cache, stale filehandles, I/O bytes, thread count, deprecated histograms, and read-ahead cache placeholders, then delegates generic RPC service stats to `svc_seq_show`. With `CONFIG_NFSD_V4`, it also prints per-NFSv4-operation counters and write-delegation getattr count.

Initialization calls `svc_proc_register` with the namespace's service stats object and generated proc ops; shutdown calls `svc_proc_unregister`.

## Dependencies
- `seq_file`, module/proc helpers, SUNRPC stats, net namespace infrastructure, and `nfsd.h`.
- Per-net counter storage and counter indexes from NFSD net namespace/stat headers.
- Global `nfsd_th_cnt` from `nfssvc.c`.

## Integration Points
- `nfsctl.c` calls `nfsd_proc_stat_init` and `nfsd_proc_stat_shutdown` from pernet init/exit.
- `stats.h` inline increment/add helpers update the counters displayed here.
- SUNRPC service statistics are initialized in `nfsctl.c` and populated through RPC processing.

## Risks
- Proc output is a long-standing userspace ABI; even deprecated placeholder fields are preserved and should not be casually removed or reordered.
- `percpu_counter_sum_positive` trades exact instantaneous values for scalable counter access.
- Optional v4 output changes the visible format depending on build configuration.

## Test/Build Signals
- Build with and without `CONFIG_NFSD_V4`.
- Runtime smoke tests should read `/proc/net/rpc/nfsd` before and after NFS traffic and verify rc/fh/io/thread/proc counters move as expected.
- Namespace tests should ensure registration and unregistration happen per net namespace.
