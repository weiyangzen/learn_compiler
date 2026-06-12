# Research: sources/linux/arch/arm64/include/asm/sparsemem.h

## Purpose
This header defines arm64 sparse-memory sizing limits and section-size policy derived from page size and physical-address capability.

## Important APIs/data structures
Important exports are `MAX_PHYSMEM_BITS`, `MAX_POSSIBLE_PHYSMEM_BITS`, and `SECTION_SIZE_BITS`, which is 29 for 64 KiB pages and 27 otherwise.

## Control flow
The only branching is compile-time selection of section size based on `CONFIG_ARM64_64K_PAGES`. The comments explain why: the section must be large enough to support vmemmap and huge-page constraints for each base page size.

## Dependencies
It depends on `asm/pgtable-prot.h` for `PHYS_MASK_SHIFT`.

## Integration points
Sparsemem/vmemmap setup uses these constants when sizing memory sections and planning memmap layout. The values are tied back to page-table/address-space limits chosen earlier in the MM stack.

## Risks
Bad section sizing would break sparsemem builds or make huge-page/vmemmap assumptions invalid. The comments make it clear that smaller sections can fail at build time because they violate generic MM constraints.

## Test/build signals
The primary signal is successful build and boot for each page-size configuration. If `SECTION_SIZE_BITS` is too small, build or runtime memory layout failures occur quickly.
