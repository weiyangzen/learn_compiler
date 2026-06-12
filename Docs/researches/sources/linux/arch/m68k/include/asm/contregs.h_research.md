# Research: sources/linux/arch/m68k/include/asm/contregs.h

## Purpose
This header defines alternate address-space control register addresses for Sun-style MMU and control spaces used by some m68k Sun platforms.

## Important APIs/Data Structures
The interface is purely macro-based: `AC_*` constants for ID PROM, pagemap, segmap, context, cache/reset enables, synchronous/asynchronous fault registers, LEDs, boot SCC access, and several MMU-specific control-register offsets such as `AC_M_PCR`, `AC_M_CTPR`, `AC_M_CXR`, `AC_M_SFSR`, and related processor-specific registers.

## Control Flow
There are no functions. Consumers use the constants to synthesize addresses in the ASI control space and then perform the actual register accesses in platform-specific code.

## Dependencies
The file is self-contained but semantically depends on Sun3/Sun4/Sun4c-style control-space conventions described in external platform documentation.

## Integration Points
It integrates with Sun m68k MMU, cache, LED, DVMA, and fault-handling code that must access alternate control-space addresses.

## Risks
Because the same offsets can mean different things on different processor families, misuse across models is easy. The header is a raw constant table with no type or platform checking.

## Test/Build Signals
Signals are indirect: successful build of Sun platform low-level code and correct behavior of MMU, fault, and control-space operations at runtime.
