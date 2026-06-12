# Research: sources/linux/include/vdso/align.h

## Purpose
This vDSO header provides alignment helper macros usable in generic vDSO code without pulling in heavier kernel headers.

## Important APIs/Data Structures
It defines `ALIGN`, `ALIGN_DOWN`, `__ALIGN_MASK`, `PTR_ALIGN`, `PTR_ALIGN_DOWN`, and `IS_ALIGNED`, all based on kernel constant-alignment macros.

## Control Flow
There is no runtime flow beyond macro expansion. Callers use these helpers to round integer or pointer values up/down and test alignment.

## Dependencies
It includes `<vdso/const.h>`, which supplies `__ALIGN_KERNEL` and related constant helpers.

## Integration Points
It is used by vDSO layout and datapage code, including page-aligned architecture data sizing.

## Risks
Macro arguments may be evaluated in expression contexts and must have sane power-of-two alignment values. Pointer casts rely on `typeof`, so this is kernel/vDSO C rather than strict ISO C.

## Test/Build Signals
Signals include vDSO compilation for all architectures and correct page-aligned VVAR/vDSO data sizing.
