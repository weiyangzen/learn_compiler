# Research: sources/linux/arch/powerpc/mm/init_64.c

## Purpose
Collects 64-bit PowerPC MM initialization and sparsemem/vmemmap management. It covers vmemmap population/free, radix-vs-hash early MMU selection, memory block sizing, and several ppc64-specific early-boot MM policy decisions.

## Important APIs and Data Structures
- Public helpers include `vmemmap_populate()`, `vmemmap_free()`, `mmu_early_init_devtree()`, and `vmemmap_populated()`.
- Vmemmap bookkeeping uses linked `struct vmemmap_backing` entries in `vmemmap_list`, the recycled-node pointer `next`, and counters `num_left`/`num_freed`.
- 64-bit MMU policy state includes `mmu_lpid_bits`, `mmu_pid_bits`, `disable_radix`, and `memory_block_size`.

## Control Flow
The sparsemem half detects whether a subsection range is already represented, allocates vmemmap backing pages either from altmap or normal memory, records them in a custom linked list, and installs or removes mappings depending on hotplug events. The early MMU half parses the device tree for LPID/PID widths and memory block sizing, checks hypervisor vector 5 compatibility, honors `disable_radix`, chooses radix or hash early init, and finalizes hugetlb default sizing plus memblock allocation limits.

Memory block sizing is derived either from DRMEM LMB size or by scanning DT memory nodes and shrinking from a large default until all ranges are representable. Hotplug cleanup reuses freed `vmemmap_backing` descriptors to avoid fresh allocation during later add/remove cycles.

## Dependencies
Depends on memblock, sparsemem/vmemmap internals, device tree scanning, hash/radix backend hooks, hugetlb setup, KVM feature bits, and many ppc64 architecture headers. Several code paths are conditional on `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_MEMORY_HOTPLUG`, and `CONFIG_PPC_BOOK3S_64`.

## Integration Points
This file connects firmware discovery to the chosen MMU implementation and also underpins memory hotplug for struct-page backing. Other MM code consumes `memory_block_size`, vmemmap mappings, and early radix/hash feature decisions originating here.

## Risks
The vmemmap bookkeeping is custom rather than page-table-query based, so list corruption would make hotremove leak or free the wrong backing. Early MMU selection is also high risk: once radix/hash choice and memblock limits are committed, later code assumes that geometry and feature set are stable.

## Test and Build Signals
Contains `early_param("disable_radix", ...)` and multiple exported/externally consumed globals. Build behavior varies heavily with `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_PPC_BOOK3S_64`, and hypervisor mode.
