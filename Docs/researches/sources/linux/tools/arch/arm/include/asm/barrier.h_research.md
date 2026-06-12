# Research: sources/linux/tools/arch/arm/include/asm/barrier.h

## Purpose
This tools header provides ARM memory barrier macros for userspace tools using kernel-style synchronization primitives.

## Important APIs/Data Structures
It defines `mb()`, `wmb()`, and `rmb()` as calls through the ARM kernel user helper address `0xffff0fa0`.

## Control Flow
At macro expansion time, each barrier emits an indirect call to the fixed helper address, relying on the ARM kernel-provided memory barrier helper.

## Dependencies
It depends on ARM Linux user helpers being available at the fixed address and on compiling for 32-bit ARM.

## Integration Points
Tools code that includes `asm/barrier.h` can use common barrier names across architectures.

## Risks
The fixed helper address is architecture-specific. Use outside the intended ARM Linux environment is unsafe or unbuildable.

## Test/Build Signals
ARM tools builds should compile and execute barrier users without illegal-instruction or bad-address failures on supported kernels.
