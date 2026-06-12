# Research: sources/linux/arch/alpha/include/asm/hw_irq.h

## Purpose
This header declares low-level Alpha IRQ accounting variables and computes the actual IRQ-space size used by platform code.

## Important APIs/data structures
- `irq_err_count`: global error counter.
- `DECLARE_PER_CPU(unsigned long, irq_pmi_count)`: per-CPU performance-monitor interrupt count.
- `ACTUAL_NR_IRQS`: either `alpha_mv.nr_irqs` for generic kernels or compile-time `NR_IRQS` otherwise.

## Control flow
Compile-time configuration selects whether the real IRQ count is dynamic through the machine vector or static from the platform configuration.

## Dependencies
- Per-CPU infrastructure and `alpha_mv`/`NR_IRQS` definitions from the rest of the Alpha IRQ stack.

## Integration points
- Used by Alpha interrupt controller and accounting code.
- Bridges compile-time IRQ array sizing with runtime machine-vector IRQ capacity.

## Risks
- Generic kernels must keep `alpha_mv.nr_irqs` coherent with the underlying platform or IRQ allocation/accounting will be wrong.

## Test/build signals
- Validation is by correct interrupt subsystem builds and sensible IRQ accounting at runtime.
