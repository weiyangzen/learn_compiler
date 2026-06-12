# Research: sources/linux/arch/x86/xen/grant-table.c

## Purpose
Implements the x86-specific virtual mapping support for Xen grant tables. It allocates kernel virtual space for shared/status grant frames, records the target PTEs, and installs or removes MFN-backed mappings there.

## Important APIs/Data Structures
- `struct gnttab_vm_area`: bundles a `vm_struct`, captured PTE array, and cursor index.
- `arch_gnttab_map_shared()` / `arch_gnttab_map_status()`: populate the preallocated areas with grant/shared or grant/status frames.
- `arch_gnttab_unmap()`: clears the relevant PTEs.
- `arch_gnttab_init()`: allocates both mapping areas for PV guests.
- `xen_pvh_gnttab_setup()`: PVH initcall that prepares auto-translated grant frame mappings.

## Control Flow
Initialization allocates virtual address space and discovers the PTE addresses covering it through `apply_to_page_range()`. Later map operations write MFN-backed PTEs into those captured slots. Unmap operations clear them again. In PVH mode, an early `core_initcall` pre-populates `xen_auto_xlat_grant_frames` before the generic grant-table init path runs.

## Dependencies
- Xen grant-table interfaces and PV/PVH domain detection.
- VM allocation helpers, `init_mm`, PTE manipulation, and optional ballooned-page translation support for PVH.

## Integration Points
- Used by the generic Xen grant-table subsystem for x86 guests.
- PVH mode integrates with `xen_xlate_map_ballooned_pages()` and `xen_auto_xlat_grant_frames`.

## Risks
- Mapping code assumes the pre-captured PTE pointers remain valid for the lifetime of the allocated VM areas.
- Partial init failure must free both VM area and PTE bookkeeping or the grant table layer leaks address space.

## Test/Build Signals
- Always built in the Xen x86 subtree, but runtime behavior is mode-dependent.
- PVH setup uses `core_initcall`, which is an important ordering signal: the auto-translation frames must exist before generic grant-table initialization.
