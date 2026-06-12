# Research: sources/linux/arch/x86/entry/vdso/vdso32/vgetcpu.c

## Purpose
Provides the 32-bit vDSO `getcpu()` object by including the shared x86 implementation from `common/vgetcpu.c`.

## Important APIs/Data Structures
The file contains only `#include "common/vgetcpu.c"`, so the important exported interfaces are inherited `__vdso_getcpu` and its weak alias `getcpu`.

## Control Flow
There is no standalone control flow; the included common source performs the CPU/node read and returns success.

## Dependencies
Depends on the shared `vdso/common/vgetcpu.c` implementation and the surrounding 32-bit vDSO build configuration.

## Integration Points
This wrapper produces the 32-bit image’s dedicated object while sharing the common implementation text with other x86 vDSO variants.

## Risks
The wrapper itself is risk-free apart from include-path or macro-configuration mistakes. Any semantic risk is inherited from the common `getcpu()` implementation and vvar data layout.

## Test/Build Signals
Build signals are successful inclusion into the 32-bit image. Runtime signals are correct `getcpu()` values from 32-bit user processes without a kernel transition.
