# Research: sources/linux/arch/alpha/include/asm/hardirq.h

## Purpose
This header supplies the Alpha hook for hard IRQ support and exports the bad-IRQ acknowledgement entry point.

## Important APIs/data structures
- `ack_bad_irq(unsigned int irq)` declaration and macro re-export.
- Inclusion of `asm-generic/hardirq.h` for generic hardirq state infrastructure.

## Control flow
No local runtime logic beyond the declared bad-IRQ handler existing elsewhere.

## Dependencies
- Generic hardirq support.

## Integration points
- Used by Alpha interrupt handling paths and generic IRQ code when a spurious/bad interrupt must be acknowledged.

## Risks
- Behavior depends entirely on the external `ack_bad_irq` implementation.

## Test/build signals
- Build signal is successful interrupt subsystem compilation and linkage.
- Runtime signal is graceful handling/logging of invalid IRQ vectors.
