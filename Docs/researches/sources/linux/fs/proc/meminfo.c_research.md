# Research: sources/linux/fs/proc/meminfo.c

## Purpose
Implements `/proc/meminfo`, the global memory summary consumed by userspace memory monitors.

## Important APIs/data structures
`meminfo_proc_show()` collects `struct sysinfo`, VM counters, LRU counters, swap, slab, vmalloc, zswap, CMA, hugepage, and architecture-specific fields. `show_val_kb()` formats page counts as kilobytes. `arch_report_meminfo()` is a weak hook for architecture extensions.

## Control flow
Each read snapshots memory and swap state, computes cached memory and LRU buckets, prints standard fields in the established order, conditionally emits config-dependent fields, calls `hugetlb_report_meminfo()`, then calls the weak architecture hook. Initialization registers a permanent single-show proc entry.

## Dependencies
Depends on MM, vmstat, swap, hugetlb, memblock, percpu allocator, vmalloc, zswap, CMA, memory failure, transparent hugepage, unaccepted memory, and proc/seq APIs.

## Integration points
Registered as `/proc/meminfo` by `fs_initcall`. It aggregates counters maintained across the MM subsystem and exposes optional architecture and hugepage reports.

## Risks
The text fields and ordering are userspace ABI. Counter snapshots are not atomic across all subsystems, so transient inconsistencies are expected. New fields must consider tooling compatibility and config-specific visibility.

## Test/build signals
Build matrix should include highmem, no-MMU, zswap, CMA, memory failure, THP, unaccepted memory, and hugetlb options. Runtime signals include present standard fields, correct kB scaling, nonnegative cached value, and expected optional fields for enabled configs.
