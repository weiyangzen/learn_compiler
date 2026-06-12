# Research: sources/linux/arch/alpha/include/asm/irq.h

## Purpose
This header defines the Alpha IRQ namespace sizing rules and a few small architecture IRQ helpers.

## Important APIs/data structures
- `NR_IRQS` selection tree across generic and platform-specific Alpha configurations.
- `irq_canonicalize(int irq)`: remaps legacy IRQ 2 to IRQ 9.
- `perf_irq`: function pointer hook for performance-monitor interrupts.
- Forward declaration of `struct pt_regs`.

## Control flow
Compile-time configuration selects a conservative or exact upper bound for `NR_IRQS` depending on platform family. At runtime, `irq_canonicalize()` performs one small normalization branch for legacy PIC semantics.

## Dependencies
- `linux/linkage.h` and Kconfig platform symbols.
- `alpha_mv.nr_irqs` is indirectly related through `hw_irq.h` on generic builds.

## Integration points
- Used to size static IRQ data structures and by low-level interrupt code.
- `perf_irq` allows platform/perf code to install an Alpha-specific PMU interrupt handler.

## Risks
- The generic-kernel `NR_IRQS` values are intentionally upper bounds; code must use runtime counts where exactness matters.
- Large IRQ spaces for Marvel/Wildfire increase memory pressure if callers assume small static arrays.

## Test/build signals
- Build signal is correct IRQ array sizing across Alpha platform configs.
- Runtime signals include correct legacy IRQ remapping and functioning PMU interrupt dispatch.
