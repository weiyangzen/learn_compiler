# Research: sources/linux/arch/loongarch/include/asm/regdef.h

## Purpose
Maps LoongArch general-purpose register numbers to canonical assembly names, letting handwritten assembly share one register vocabulary across boot, entry, FPU, and exception code.

## Important APIs/Data Structures
Notable macros/constants: `zero`, `ra`, `tp`, `sp`, `a0`, `a1`, `a2`, `a3`, `a4`, `a5`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
