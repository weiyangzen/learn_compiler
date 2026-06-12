# Research: sources/linux/drivers/hv/mshv_debugfs.c

## Purpose
This file implements `/sys/kernel/debug/mshv` for Hyper-V/MSHV statistics. It maps hypervisor stats pages and creates read-only debugfs `stats` files for hypervisor, logical processor, parent partition, child partitions, and VPs.

## Important APIs/Data Structures
- Global dentries track the root `mshv` directory, the partition subtree, LP subtree, parent partition stats, and parent VP stats.
- Stats mapping helpers call `hv_map_stats_page()`/`hv_unmap_stats_page()` for `HV_STATS_OBJECT_HYPERVISOR`, `LOGICAL_PROCESSOR`, `PARTITION`, and `VP`.
- `lp_stats_show()`, `hv_stats_show()`, `partition_stats_show()`, and `vp_stats_show()` print named counters from arrays included from `mshv_debugfs_counters.c`.
- Public functions are `mshv_debugfs_init()`, `mshv_debugfs_exit()`, `mshv_debugfs_partition_create/remove()`, and `mshv_debugfs_vp_create/remove()`.

## Control Flow
Initialization creates `debugfs/mshv`. On root partitions, it maps the hypervisor stats page first, uses its logical-processor counter to size LP stats, then creates `lp/<index>/stats` entries. It always creates a `partition` subtree for the current partition and per-online-CPU parent VP stats. Partition and VP creation hooks add child partition directories and VP stats files after the corresponding hypervisor stats pages are mapped.

Removal reverses the process: debugfs nodes are removed recursively, mapped stats pages are unmapped, and arrays storing stats-page pointers or dentries are freed. Partition/VP display prefers PARENT stats values when nonzero and falls back to SELF values.

## Dependencies
The file depends on `linux/debugfs.h`, seq-file show helpers, Hyper-V stats page ABI definitions from `asm/mshyperv.h`, local MSHV structures from `mshv_root.h`, common helpers from `mshv.h`, and the local counter-name table in `mshv_debugfs_counters.c`.

## Integration Points
`mshv_root_main.c` calls `mshv_debugfs_init()` during module init, creates partition/VP nodes from partition initialization and VP creation, and removes them during teardown. `mshv_root_hv_call.c` supplies stats-page mapping/unmapping. `mshv_root_main.c` also exports `mshv_vp_stats_map/unmap()` used for parent VP debugfs entries.

## Risks
Stats mappings are hypervisor resources and must be unmapped on all error paths. Parent-area stats can be unsupported or inaccessible for L1VH, so fallback to SELF must remain correct. The parent VP removal loop assumes entries exist for online CPUs created during init. The file is under `CONFIG_DEBUG_FS`; callers must tolerate no-op stubs when debugfs is disabled.

## Test/Build Signals
Build signals include `CONFIG_DEBUG_FS`, inclusion guard `MSHV_DEBUGFS_C` for the counters table, and static assertion that SELF/PARENT indices are usable as array indexes. Runtime signals include the presence of `/sys/kernel/debug/mshv/stats`, `lp/*/stats`, `partition/self` or partition-id directories, and readable named counters without map/unmap errors.
