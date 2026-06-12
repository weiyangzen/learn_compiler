# Research: sources/linux/arch/mips/ralink/irq-gic.c

## Purpose
This file provides the Ralink/MT7621 interrupt initialization path when the MIPS GIC is in use. It mainly delegates to generic irqchip support and exposes the performance-counter interrupt query.

## Important APIs/data structures
- `get_c0_perfcount_int()`: returns the GIC-mapped performance-counter interrupt.
- `arch_init_irq()`: initializes irqchips.

## Control flow
`arch_init_irq()` simply calls `irqchip_init()` so the generic irqchip framework can initialize the GIC and related controllers from DT. `get_c0_perfcount_int()` forwards to `gic_get_c0_perfcount_int()` and exports the result.

## Dependencies
- MIPS GIC support and generic irqchip/OF initialization.
- MT7621-class configuration selecting `CONFIG_MIPS_GIC`.

## Integration points
- Used instead of the legacy `irq.c` path when the Ralink build selects the GIC interrupt model.
- The exported performance-counter IRQ is consumed by kernel perf/timer code expecting an architecture hook.

## Risks
- All substantive behavior lives in generic GIC support; this wrapper offers no fallback if DT or GIC setup is wrong.

## Test/build signals
- Successful boot with working interrupts on MT7621 validates this path.
- Perf-counter interrupt functionality is the key signal for `get_c0_perfcount_int()`.
