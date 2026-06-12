# Research: sources/linux/arch/mips/include/asm/mips-boards/maltaint.h

## Purpose
This header enumerates the interrupt-number layout used by Malta systems across CPU-local, ISA-compatible, and MSC01/SOC-it interrupt domains.

## Important APIs/data structures
- Base values `MALTA_INT_BASE`, `MSC01C_INT_BASE`, `MSC01E_INT_BASE`.
- CPU interrupt offsets such as `MIPSCPU_INT_SW0`, `MIPSCPU_INT_I8259A`, `MIPSCPU_INT_GIC`, `MIPSCPU_INT_COREHI`, `MIPSCPU_INT_CORELO`.
- SOC-it Classic and EIC offsets such as `MSC01C_INT_TMR`, `MSC01E_INT_PCI`, `MSC01E_INT_PERFCTR`.

## Control flow
There is no executable logic. Runtime code uses these constants to:
1. Build interrupt-domain mappings.
2. Program cascade/chained handlers.
3. Interpret pending interrupt numbers consistently across Malta variants.

## Dependencies
- None beyond the generic interrupt subsystem consuming the constants.

## Integration points
- Malta IRQ setup, i8259 cascade wiring, GIC chained interrupt setup, and SOC-it interrupt controller code.

## Risks
- Numeric mismatches between these definitions and platform wiring would misroute interrupts system-wide.
- The aliasing of `MIPSCPU_INT_MB0` as both `I8259A` and `GIC` reflects variant-specific reuse and can confuse consumers that ignore board context.

## Test/build signals
- Build signal is successful use in Malta interrupt setup code.
- Runtime signals are correct IRQ numbering, timer interrupts, PCI interrupts, and cascaded interrupt delivery.
