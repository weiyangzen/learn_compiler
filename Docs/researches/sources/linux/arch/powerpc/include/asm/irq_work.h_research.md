# Research: sources/linux/arch/powerpc/include/asm/irq_work.h

## Purpose
Advertises that PowerPC supports interrupt-backed `irq_work`. The header is intentionally minimal.

## Important APIs/Data Structures
- `arch_irq_work_has_interrupt()` always returns `true`.

## Control Flow
- Generic `irq_work` code calls the helper to decide whether queued work can rely on an interrupt for delivery.

## Dependencies
- Depends only on generic `irq_work` expectations.

## Integration Points
- Consumed by the generic `irq_work` subsystem.

## Risks
- The claim is global and unconditional, so it must remain true across supported PowerPC configurations.

## Test/Build Signals
- Compile-time coverage is trivial.
- Runtime validation is indirect through functioning `irq_work` delivery.
