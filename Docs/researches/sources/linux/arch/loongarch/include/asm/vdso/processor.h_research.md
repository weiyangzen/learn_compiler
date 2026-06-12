# Research: sources/linux/arch/loongarch/include/asm/vdso/processor.h

## Purpose
Exposes processor-local helpers needed by VDSO code without pulling in full kernel processor headers.

## Important APIs/Data Structures
Notable macros/constants: `__ASM_VDSO_PROCESSOR_H`, `cpu_relax`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax.

## Integration Points
This file sits on the kernel/userspace boundary for the VDSO mapping and therefore must stay aligned with both kernel VDSO build code and the userspace-visible helper ABI.

## Risks
FP/SIMD state handling must preserve per-task ownership exactly; missing save/restore steps can corrupt user computations in ways that surface far from the bug.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
