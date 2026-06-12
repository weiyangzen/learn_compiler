# Research: sources/linux/include/xen/arm/page.h

## Purpose
This header defines ARM Xen address translation helpers between pseudo-physical frames, guest frames, bus frames, virtual addresses, and machine-like address wrappers.

## Important APIs/Data Structures
`xmaddr_t` wraps a Xen machine address and `xpaddr_t` wraps a pseudo-physical address, with `XMADDR` and `XPADDR` constructors. `phys_to_machine_mapping_valid` is always true and `INVALID_P2M_ENTRY` marks failed lookups. Helpers include `pfn_to_gfn`, `gfn_to_pfn`, `pfn_to_bfn`, `bfn_to_pfn`, `virt_to_gfn`, `gfn_to_virt`, `percpu_to_gfn`, and a BUG-only `arbitrary_virt_to_machine`. External functions manage foreign grant mappings and p2m updates: `set_foreign_p2m_mapping`, `clear_foreign_p2m_mapping`, `__set_phys_to_machine`, `__set_phys_to_machine_multi`, and `xen_arch_need_swiotlb`.

## Control Flow
Normal ARM HVM guests treat PFN and GFN as identical. Bus-frame conversion optionally consults the `phys_to_mach` rbtree through `__pfn_to_mfn` and falls back to PFN when no mapping exists. Grant-table map/unmap paths call the foreign p2m helpers to install or clear grant-backed page mappings. DMA paths query `xen_arch_need_swiotlb`.

## Dependencies
The header includes ARM page, Linux PFN/types/DMA/pgtable headers, Xen core state, and Xen grant-table interface definitions. It depends on the `phys_to_mach` rbtree maintained elsewhere.

## Integration Points
It integrates Xen ARM memory translation with grant-table mapping, DMA/SWIOTLB decisions, per-CPU address conversion, and common Xen page helpers.

## Risks
The comment warns that pseudo-physical frames are based on Xen's 4KB granularity even if Linux pages differ; direct PV-driver use can be incorrect. `virt_to_gfn` warns on invalid virtual addresses. `arbitrary_virt_to_machine` is not valid for ARM HVM and intentionally BUGs.

## Test/Build Signals
Build signals include successful ARM Xen compilation with grant-table types. Runtime signals include correct PFN/GFN conversion, valid foreign grant mappings, expected bus-frame translation through `phys_to_mach`, and DMA fallback behavior when SWIOTLB is required.
