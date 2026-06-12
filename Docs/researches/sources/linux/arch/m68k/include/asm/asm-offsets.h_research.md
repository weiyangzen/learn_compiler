# Research: sources/linux/arch/m68k/include/asm/asm-offsets.h

## Purpose
This header is a thin forwarding include that exposes the generated m68k assembly offsets to C or assembly users through the normal `asm/asm-offsets.h` path.

## Important APIs/Data Structures
There are no local APIs or structures. The entire contract is `#include <generated/asm-offsets.h>`, which pulls in build-generated constants describing structure offsets and layout details needed by low-level assembly.

## Control Flow
No runtime control flow exists. During preprocessing, inclusion is redirected to the generated header emitted by the kernel build.

## Dependencies
Its only dependency is the generated file `generated/asm-offsets.h`, which must have been produced by the relevant `asm-offsets` build step.

## Integration Points
It sits between low-level assembly/C code and the generated-offset pipeline, allowing consumers to depend on a stable include name while the underlying values are build-produced.

## Risks
If the generated header is missing or stale, low-level code can fail to compile or, worse, compile against incorrect offsets. The header itself provides no fallback behavior.

## Test/Build Signals
The signal is entirely build-time: successful generation of `generated/asm-offsets.h` and successful compilation of any consumer that includes `asm/asm-offsets.h`.
