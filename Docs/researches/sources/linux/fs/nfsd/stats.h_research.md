# Research: sources/linux/fs/nfsd/stats.h

## Purpose
`stats.h` declares proc stats lifecycle hooks and provides inline helpers for updating NFSD per-network-namespace and per-export statistics. It centralizes counter index usage for reply cache, stale filehandles, I/O bytes, payload misses, duplicate reply cache memory, and optional v4 delegation getattr metrics.

## Important APIs/Data Structures
- Proc hooks: `nfsd_proc_stat_init` and `nfsd_proc_stat_shutdown`.
- Reply cache helpers: `nfsd_stats_rc_hits_inc`, `nfsd_stats_rc_misses_inc`, and `nfsd_stats_rc_nocache_inc`.
- Filehandle helper: `nfsd_stats_fh_stale_inc`, which also updates per-export stale counters when available.
- I/O helpers: `nfsd_stats_io_read_add` and `nfsd_stats_io_write_add`, also mirrored to export stats.
- Duplicate reply cache helpers: `nfsd_stats_payload_misses_inc`, `nfsd_stats_drc_mem_usage_add`, and `nfsd_stats_drc_mem_usage_sub`.
- Optional v4 helper: `nfsd_stats_wdeleg_getattr_inc`.

## Control Flow
Callers update counters by passing the relevant `struct nfsd_net` and, where applicable, `struct svc_export`. The inline functions apply `percpu_counter_inc`, `percpu_counter_add`, or `percpu_counter_sub` to the namespace counter array and conditionally to the export stats counter array.

## Dependencies
- Counter indexes from `uapi/linux/nfsd/stats.h`.
- `linux/percpu_counter.h`.
- Forward-visible NFSD structs such as `nfsd_net` and `svc_export`, typically available through including `nfsd.h` or related headers.

## Integration Points
- `nfsfh.c` calls `nfsd_stats_fh_stale_inc` on stale handle errors.
- Reply cache and I/O implementation files update counters through these helpers.
- `stats.c` reads the same counters for `/proc/net/rpc/nfsd`.
- Export stats are updated in parallel when `exp->ex_stats` exists.

## Risks
- Inline helpers assume `nn->counter` and export counter arrays were initialized; callers must run only after pernet/export stats setup.
- Passing a null or stale export pointer would skip or corrupt per-export stats; helpers guard only the null case.
- Counter index mismatches with the UAPI enum would make proc output misleading.

## Test/Build Signals
- Compile with `CONFIG_NFSD_V4` to include the write-delegation helper.
- Runtime tests should compare namespace totals against per-export totals for read/write and stale-handle events.
- Counter initialization and teardown should be checked under network namespace create/destroy stress.
