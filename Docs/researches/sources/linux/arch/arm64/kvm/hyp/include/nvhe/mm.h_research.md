# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/mm.h

## Purpose
This header declares the nVHE hyp virtual-memory management interface for fixmaps, idmaps, vector mappings, private VA allocation, and protected-kernel mapping creation.

## Important APIs/Data Structures
- Externs `pkvm_pgtable` and `pkvm_pgd_lock`.
- Declares fixmap helpers (`hyp_create_fixmap()`, `hyp_fixmap_map()`, `hyp_fixmap_unmap()`, `hyp_fixblock_map()`), idmap/vector setup, vmemmap backing, vector-slot selection, and mapping/allocation helpers such as `pkvm_create_mappings()` and `pkvm_alloc_private_va_range()`.

## Control Flow
- The API splits into temporary mapping helpers, one-time mapping setup helpers, and permanent private mapping/VA allocation helpers for the protected hyp address space.

## Dependencies
- Depends on generic KVM pgtable types, Spectre vector selection enums, memblock types, and hyp memory metadata.

## Integration Points
- Tracing, event enablement, and memory-protection code use fixmaps to touch otherwise unmapped physical data.
- pKVM initialization uses the mapping and stack creation helpers when constructing private EL2 VA space.

## Risks
- Temporary fixmap misuse can leave stale mappings or create aliasing bugs in hyp.
- Mapping helpers are part of the trusted memory-management base for pKVM.

## Test/Build Signals
- Build signal is declaration consistency with the mm implementation.
- Runtime validation is indirect through successful hyp initialization, tracing, and memory-management operations.
