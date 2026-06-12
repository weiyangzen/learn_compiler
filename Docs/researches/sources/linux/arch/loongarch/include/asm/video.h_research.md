# Research: sources/linux/arch/loongarch/include/asm/video.h

## Purpose
Publishes LoongArch video/firmware frame-buffer definitions used during early display and screen-info handoff.

## Important APIs/Data Structures
Notable macros/constants: `fb_memcpy_fromio`, `fb_memcpy_toio`, `fb_memset`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `linux/compiler.h`, `linux/string.h`, `asm-generic/video.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
