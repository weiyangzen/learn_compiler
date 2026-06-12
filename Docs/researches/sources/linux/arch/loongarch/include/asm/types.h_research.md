# Research: sources/linux/arch/loongarch/include/asm/types.h

## Purpose
Supplies architecture-specific type exposure rules for UAPI and kernel builds.

## Important APIs/Data Structures
Notable macros/constants: `_ULCAST_`, `_U64CAST_`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `asm-generic/int-ll64.h`, `uapi/asm/types.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
