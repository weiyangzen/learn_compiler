# Research: sources/linux/drivers/staging/media/atomisp/pci/mmu_defs.h

## Purpose
Defines low-level MMU register indices and register alignment.

## Important APIs/Data Structures
Macros include `_HRT_MMU_INVALIDATE_TLB_REG_IDX`, `_HRT_MMU_PAGE_TABLE_BASE_ADDRESS_REG_IDX`, and `_HRT_MMU_REG_ALIGN`.

## Control Flow
No executable flow. Hardware access code uses these constants to address MMU registers.

## Dependencies
None beyond preprocessor usage.

## Integration Points
Used by device-specific MMU register programming and TLB/page-table-base setup.

## Risks
Incorrect register indexes can invalidate the wrong register or program a bad page-table base. The alignment value assumes 32-bit register spacing.

## Test/Build Signals
Compile catches consumers of renamed macros. Hardware tests should validate TLB invalidate and page-table base programming.
