# Research: sources/linux/arch/sparc/mm/Makefile

## Purpose
Defines which SPARC MM implementation objects are built for 32-bit and 64-bit kernels, including fault handlers, initialization code, cache/TLB backends, IOMMU support, huge page support, and execmem support.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPARC64)` adds `ultra.o`, `tlb.o`, `tsb.o`.
- `obj-y` always selects `fault_$(BITS).o` and `init_$(BITS).o`.
- `obj-$(CONFIG_SPARC32)` selects SRMMU, IOMMU, IO-UNIT, cache/TLB backends, and LEON support.
- `obj-$(CONFIG_HUGETLB_PAGE)` and `obj-$(CONFIG_EXECMEM)` gate optional MM features.

## Control Flow
- Pure build-time dispatch: Kbuild expands `$(BITS)` and configuration symbols to choose the architecture MM object set.
- 32-bit and 64-bit builds share the same directory but diverge materially through these selectors.

## Dependencies
- Depends on Kbuild configuration symbols such as `CONFIG_SPARC32`, `CONFIG_SPARC64`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_EXECMEM`.

## Integration Points
- This file is the top-level integration map for the SPARC MM subtree.
- It determines which of the listed source files can ever participate in a given kernel image.

## Risks
- A missing object entry can orphan valid implementation code with no compile-time error unless a symbol is referenced elsewhere.
- Feature-gated files like `hugetlbpage.c` and `execmem.c` may get less routine coverage than always-built fault/init files.

## Test/Build Signals
- Successful architecture builds for both SPARC32 and SPARC64 are the primary signal.
- Optional config combinations matter because this Makefile controls most subtree reachability.
