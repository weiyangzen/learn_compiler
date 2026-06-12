# Research: sources/linux/mm/Kconfig

## Purpose

`mm/Kconfig` defines the main Memory Management configuration menu. It controls swap, compressed swap, slab behavior, memory models, hotplug, compaction, migration, huge pages, CMA, userfaultfd, LRU generation, device memory, and many architecture capability switches that shape which memory-management code is compiled.

## Important APIs and Data Structures

- User-facing menus include swap/zswap, zsmalloc, slab allocator options, memory model selection, memory hotplug, transparent huge pages, CMA, userfaultfd, and LRU generation.
- Major symbols include `SWAP`, `ZSWAP`, `ZSMALLOC`, `SLUB`, `SLUB_TINY`, `SHUFFLE_PAGE_ALLOCATOR`, `SPARSEMEM`, `FLATMEM`, `MEMORY_HOTPLUG`, `BALLOON`, `BALLOON_MIGRATION`, `COMPACTION`, `MIGRATION`, `CMA`, `ZONE_DEVICE`, `HMM_MIRROR`, `USERFAULTFD`, `LRU_GEN`, and `PER_VMA_LOCK`.
- Capability symbols such as `ARCH_ENABLE_MEMORY_HOTPLUG`, `ARCH_SUPPORTS_MEMORY_FAILURE`, `ARCH_SUPPORTS_PER_VMA_LOCK`, and `ARCH_HAS_*` let architecture Kconfig files expose supported MM features.
- String/int values include default zswap compressor, zsmalloc chain size, mmap minimum address, CMA area count, page-block order, and default stack size.

## Control Flow

Kconfig evaluates dependency, select, default, choice, and menu relationships to produce configuration symbols. Those symbols then drive `mm/Makefile`, architecture code, and conditional compilation across memory-management sources. Several options also establish runtime defaults that can be overridden by kernel command-line parameters.

## Dependencies

The file depends heavily on architecture-provided capability symbols, generic kernel facilities such as `MMU`, `BLOCK`, `DEBUG_FS`, `SYSFS`, `CGROUPS`, `MEMCG`, `HUGETLBFS`, and crypto algorithms selected by zswap compressor choices. It sources `mm/damon/Kconfig` at the end.

## Integration Points

The symbols here map directly to object selection in `mm/Makefile` and to feature guards throughout the kernel. Examples in the listed set include `CONFIG_BALLOON` building `balloon.o`, `CONFIG_HAVE_BOOTMEM_INFO_NODE` building `bootmem_info.o`, and `CONFIG_MEMCG` plus `CONFIG_BPF_SYSCALL` building `bpf_memcontrol.o`.

## Risks

Incorrect dependencies can expose unsupported MM features on an architecture or hide required helper code. `select` statements can force lower-level facilities without their usual prompts, so they must only select safe prerequisites. Memory model and hotplug choices are especially sensitive because they affect struct-page layout, vmemmap setup, and boot-time memory registration.

## Test and Build Signals

Build signals include successful `olddefconfig`, `allnoconfig`, architecture defconfig, and feature-combination builds. Object selection should match enabled symbols, such as zswap compressor crypto choices, balloon migration support, sparsemem/vmemmap code, and userfaultfd page-marker support. Runtime signals include command-line overrides honoring documented defaults and enabled MM features appearing in sysfs/debugfs/proc interfaces where applicable.
