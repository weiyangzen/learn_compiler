# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/drf.h

## Purpose
Provides the central Nouveau DRF helper macro layer for field extraction, field insertion, multiword field access, register read/write wrappers, register modify helpers, and field comparisons over generated hardware register definitions.

## Important APIs/Data Structures
- Macro/register families: `DRF_LO`, `DRF_HI`, `DRF_BITS`, `DRF_MASK`, `DRF_SMASK`, `DRF_MX_MW`, `DRF_MX`, `DRF_MW`, `DRF_MW_SPANS`, `DRF_MW_SIZE`, `DRF_LW_IDX`, `DRF_LW_LO`.
- Defines 120 non-guard macro entries in this header.

## Control Flow
Generated register headers expose fields as `lo:hi` token pairs. Callers pass those symbolic fields into `NVVAL`, `NVDEF`, `DRF_RV`, `DRF_WV`, `DRF_MV`, `DRF_TV`, and related forms, which select indexed or non-indexed macro expansions and call the supplied register accessor functions.

## Dependencies
- No direct includes.
- Depends on GNU C macro behavior, statement expressions in some accessors, fixed-width integer expressions supplied by callers, and generated NVHW field definitions.

## Integration Points
- Used by generated NVHW register headers, NVKM privileged-register access macros, and NVIF push-buffer method-field helpers.
- Provides a shared vocabulary for field values (`NVVAL`), enum values (`NVDEF`), read/modify/write helpers, and multiword register fields.

## Risks
These macros depend on compile-time token concatenation, GNU C statement expressions, constant field ranges, and correct multiword array sizing. Small precedence or type mistakes here propagate to almost every register access that uses generated NVHW definitions.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling generated-register consumers and runtime register-access paths that exercise these field helpers.
