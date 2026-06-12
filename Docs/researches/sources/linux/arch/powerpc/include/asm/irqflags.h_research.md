# Research: sources/linux/arch/powerpc/include/asm/irqflags.h

## Purpose
Provides the standard arch IRQ-flags include point for PowerPC by pulling in `hw_irq.h`. It exists to satisfy the generic Linux IRQ-flag API structure.

## Important APIs/Data Structures
- No standalone APIs are defined here beyond including `asm/hw_irq.h`.

## Control Flow
- Generic code includes this header and then gains access to `arch_local_save_flags()` and related primitives from `hw_irq.h`.

## Dependencies
- Depends entirely on `asm/hw_irq.h`.

## Integration Points
- Included by generic Linux IRQ flag and locking infrastructure.

## Risks
- Any mismatch between this wrapper and `hw_irq.h` would affect wide areas of the kernel, though the wrapper itself is simple.

## Test/Build Signals
- Compile-time coverage is implicit wherever IRQ flag primitives are used.
