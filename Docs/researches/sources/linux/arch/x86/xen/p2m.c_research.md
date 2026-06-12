# Research: sources/linux/arch/x86/xen/p2m.c

## Purpose
Maintains Xen's PFN-to-MFN translation structures for x86 guests, especially PV guests. It constructs the sparse p2m tree, keeps Xen-visible `mfn_list_list` metadata in sync, supports identity and missing mappings, handles grant foreign-frame insertion, remaps non-RAM regions, and exposes debugfs state.

## Important APIs/Data Structures
- Global translation state: `xen_p2m_addr`, `xen_p2m_size`, `xen_max_p2m_pfn`, `xen_p2m_last_pfn`.
- Sparse tree support pages: `p2m_missing`, `p2m_identity`, `p2m_top_mfn`, `p2m_top_mfn_p`, and `p2m_mid_missing_mfn`.
- Setup functions: `xen_build_dynamic_phys_to_machine()`, `xen_vmalloc_p2m_tree()`, `xen_build_mfn_list_list()`, and `xen_setup_mfn_list_list()`.
- Mutation/query API: `get_phys_to_machine()`, `xen_alloc_p2m_entry()`, `set_phys_to_machine()`, `set_foreign_p2m_mapping()`, and `clear_foreign_p2m_mapping()`.
- Non-RAM remap helpers and debugfs dump support.

## Control Flow
Early PV boot seeds `xen_p2m_addr` from Xen-provided frame lists. `xen_vmalloc_p2m_tree()` then moves the logical p2m table into a vmalloc area and `xen_rebuild_p2m_list()` rebuilds missing/identity/shared pages plus parallel MFN structures. `xen_build_mfn_list_list()` and `xen_setup_mfn_list_list()` publish the Xen-visible tree metadata in shared info. Later runtime updates use `xen_alloc_p2m_entry()` to expand sparse regions safely and update generation counters so tools can synchronize. Grant-table paths temporarily install foreign frames, and non-RAM remap helpers rewrite selected PFN->MFN mappings for ACPI/PCI-style regions.

## Dependencies
- Xen shared info, grant-table hypercalls, ACPI remap hooks, and page-table helpers.
- Memblock/vmalloc/debugfs infrastructure and common Xen helpers from `debugfs.c`.

## Integration Points
- Core PFN/MFN dependency for `mmu_pv.c` and many other Xen x86 paths.
- Toolstack-visible state is published through `HYPERVISOR_shared_info->arch.*`.
- Grant-table foreign mapping and ACPI non-RAM remap logic plug directly into this file.

## Risks
- Translation updates are concurrency-sensitive and rely on `p2m_generation` barriers for toolstack synchronization.
- The sparse tree must preserve Xen's expected shape; identity/missing special cases are subtle but fundamental.
- Non-RAM remap capacity is fixed (`NR_NONRAM_REMAP = 4`) and exceeding it is fatal.

## Test/Build Signals
- Built with PV support and exports several symbols to the rest of the Xen stack.
- `fs_initcall(xen_p2m_debugfs)` provides a debugfs view of p2m element types when enabled.
- Successful PV boot, grant mapping/unmapping, and ACPI/non-RAM access are the main integration tests.
