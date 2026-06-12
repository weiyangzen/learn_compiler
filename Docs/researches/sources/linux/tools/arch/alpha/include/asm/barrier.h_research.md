# Research: sources/linux/tools/arch/alpha/include/asm/barrier.h

## Purpose
This tools header provides Alpha-specific memory barrier macros for userspace tools that need kernel-like ordering primitives.

## Important APIs/Data Structures
It defines `mb()` and `rmb()` as inline `mb` assembly with a memory clobber, and `wmb()` as inline `wmb` assembly.

## Control Flow
There is no runtime control flow beyond macro expansion at compile time. Call sites emit the corresponding Alpha barrier instruction.

## Dependencies
It depends on compiling for Alpha with an assembler that recognizes `mb` and `wmb`.

## Integration Points
Tools under `tools/` can include architecture-specific barrier headers to share kernel-style synchronization code.

## Risks
Using this header on a non-Alpha build would fail assembly. The macros provide full compiler memory clobbers but no function-call abstraction.

## Test/Build Signals
Architecture-specific tools builds for Alpha should compile sources that include `asm/barrier.h` and emit the expected barrier instructions.
