# Research: sources/linux/include/vdso/page.h

## Purpose
This header defines page-size constants for generic vDSO code based on configuration or architecture values.

## Important APIs/Data Structures
It defines `PAGE_SHIFT`, `PAGE_SIZE`, and `PAGE_MASK`, selecting `CONFIG_PAGE_SHIFT` when available and using UAPI constant macros for expression safety.

## Control Flow
There is no runtime flow. The constants are used for VVAR/vDSO page layout and alignment calculations.

## Dependencies
It includes `<uapi/linux/const.h>` and depends on `CONFIG_PAGE_SHIFT` or architecture-provided page constants.

## Integration Points
It integrates with `vdso/datapage.h` for VVAR page counts and architecture data alignment.

## Risks
Wrong page-size constants break linker symbols, page offsets, and user mappings. Assembly/C expression compatibility must be preserved.

## Test/Build Signals
Signals include successful vDSO link, correct `VDSO_NR_PAGES`, and valid runtime VVAR mapping on page-size variants.
