# Research: sources/linux/mm/Makefile

## Purpose

`mm/Makefile` selects memory-management objects for the kernel build and tunes instrumentation for allocator and MM internals. It maps Kconfig symbols to compiled files for core MM, swap, memory hotplug, memcg, huge pages, debugging, migration, zsmalloc, CMA, DAMON, and related features.

## Important APIs and Data Structures

- Instrumentation controls disable KASAN/KCSAN/KCOV for selected allocator and MM objects and enable KCSAN barrier instrumentation.
- `mmu-y` switches between `nommu.o` and the MMU object set such as `memory.o`, `mmap.o`, `rmap.o`, `vmalloc.o`, and VMA helpers.
- Always-built `obj-y` includes core files such as `filemap.o`, `page-writeback.o`, `readahead.o`, `swap.o`, `vmscan.o`, `backing-dev.o`, `mm_init.o`, `memblock.o`, `slub.o`, and `page_alloc.o`.
- Conditional object groups include swap, zswap, hugetlb, NUMA, memcg, ballooning, debug features, page reporting, zone device, HMM, userfaultfd, execmem, tmpfs quota, and tests.

## Control Flow

Kbuild reads this file while descending into `mm/`. It first sets per-object instrumentation flags, defines object groups based on `CONFIG_MMU`, then appends unconditional and conditional objects according to active Kconfig symbols. Composite object variables such as `page-alloc-y` and `memory-hotplug-*` group files under object names with module-parameter namespace comments.

## Dependencies

The file depends on the symbols defined in `mm/Kconfig`, `mm/Kconfig.debug`, architecture Kconfig, and wider subsystem symbols such as `CONFIG_BPF_SYSCALL`, `CONFIG_BLOCK`, `CONFIG_MEMCG`, `CONFIG_CGROUP_HUGETLB`, `CONFIG_DAMON`, and sanitizer options.

## Integration Points

This file is the build bridge for the listed MM C files: `backing-dev.o` is always built, `balloon.o` depends on `CONFIG_BALLOON`, `bootmem_info.o` depends on `CONFIG_HAVE_BOOTMEM_INFO_NODE`, and `bpf_memcontrol.o` depends on both `CONFIG_BPF_SYSCALL` and `CONFIG_MEMCG`.

## Risks

Wrong object selection can cause missing symbols, duplicate implementations, or code compiled without required feature guards. Instrumentation exclusions are intentional; changing them can create noisy race/coverage reports or alter allocator behavior. Conditional nesting around `CONFIG_MMU`, `CONFIG_SWAP`, and `CONFIG_BPF_SYSCALL` must preserve expected build coverage.

## Test and Build Signals

Build signals include object lists in verbose Kbuild output matching enabled Kconfig symbols. Useful combinations include MMU and NOMMU builds, swap and no-swap builds, memcg with and without BPF syscall support, debug configs, and balloon/hotplug/migration configurations.
