# Research: sources/linux/mm/show_mem.c

## Purpose

`show_mem.c` provides generic memory reporting helpers used by sysinfo paths and diagnostic `show_mem()` output. It computes available memory estimates, fills global and NUMA-node `sysinfo`, and prints detailed zone, node, page-state, migration-type, hugetlb, swap-cache, and optional allocation profiling information.

## Important APIs and Data Structures

Global counters defined here are `atomic_long_t _totalram_pages`, `unsigned long totalreserve_pages`, and `unsigned long totalcma_pages`. Exported APIs include `si_mem_available()`, `si_meminfo()`, and, under `CONFIG_NUMA`, `si_meminfo_node()`. The externally called diagnostic entry point is `__show_mem(unsigned int filter, nodemask_t *nodemask, int max_zone_idx)`.

Important helper routines are `show_mem_node_skip()` for cpuset/nodemask filtering, `show_migration_types()` for printing free-list migratetype letters, `node_has_managed_zones()` for suppressing empty nodes, and `show_free_areas()` for the bulk of diagnostic printing.

## Control Flow

`si_mem_available()` builds an estimate from free pages minus total reserves, then adds conservative portions of page cache and reclaimable kernel memory. It subtracts either half of those pools or the low watermark, whichever is smaller, to avoid overstating memory that can be freed without swapping or thrashing.

`si_meminfo()` fills a `struct sysinfo` from global page-state counters: total RAM, shared memory, free RAM, block-device buffer pages, highmem totals, and page size. `si_meminfo_node()` performs the same role per NUMA node by walking node zones and highmem zones.

`__show_mem()` prints a top-level banner, delegates detailed reporting to `show_free_areas()`, then totals present, reserved, and highmem pages across populated zones. It also prints CMA, hardware-poisoned pages, and top memory allocation tags when those configurations are enabled.

`show_free_areas()` first computes per-cpu page-list free pages for eligible zones. It prints global node page states, then per-node states, then per-zone watermarks, reserves, active/inactive counts, mlocked and CMA pages, per-cpu page-list counts, and `lowmem_reserve[]`. It finally locks each zone long enough to snapshot free-area counts and migratetypes per order, then prints hugetlb and swap-cache summaries.

## Dependencies

This file depends on mm zone/node APIs, vmstat counters, swap diagnostics, highmem helpers, hugetlb reporting, cpuset state, CMA, memory isolation migratetypes, transparent huge-page counters, zsmalloc counters, hardware poison state, and optional memory allocation profiling codetag support. Local dependencies are `internal.h` and `swap.h`.

## Integration Points

`si_meminfo()` backs sysinfo-style users that need total/free/shared memory. `si_mem_available()` feeds userspace-visible available-memory estimates, commonly surfaced through procfs-style memory reporting. `__show_mem()` is the generic diagnostic backend for kernel memory dumps and can be filtered to a nodemask or maximum zone index. Hugetlb and swap subsystems extend the output through `hugetlb_show_meminfo_node()` and `show_swap_cache_info()`.

## Risks

Most counters are snapshots and can be stale or internally inconsistent while memory state changes. This is acceptable for diagnostics but risky if interpreted as exact accounting. Zone lock hold time is minimized by taking only free-area snapshots; expanding work under the lock would harm allocator latency. Filtering through cpuset/nodemask intentionally avoids precise synchronization, so output can include transiently allowed or disallowed nodes. Formatting changes can break tools that scrape kernel logs.

## Test and Build Signals

Build coverage should include `CONFIG_NUMA`, `CONFIG_CMA`, `CONFIG_MEMORY_ISOLATION`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_ZSMALLOC`, `CONFIG_MEMORY_FAILURE`, and `CONFIG_MEM_ALLOC_PROFILING`. Runtime signals include sane `/proc/meminfo`-style available memory under page-cache and slab pressure, `show_mem()` output during OOM or sysrq, correct nodemask filtering, nonnegative available memory under low-free conditions, and no lockdep complaints while dumping free areas.
