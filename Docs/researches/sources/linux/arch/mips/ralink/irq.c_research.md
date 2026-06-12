# Research: sources/linux/arch/mips/ralink/irq.c

## Purpose
This file implements the legacy Ralink interrupt-controller path for non-GIC SoCs. It maps the SoC interrupt controller from DT, creates a legacy IRQ domain, dispatches CPU interrupt pins to Linux IRQs, and exposes timer/performance interrupt hooks.

## Important APIs/data structures
- `rt_intc_regs[]`: register-offset table, optionally overridden by DT.
- `rt_intc_membase`: remapped interrupt-controller base.
- `ralink_intc_irq_chip`: simple mask/unmask IRQ chip for SoC interrupt lines.
- `ralink_intc_irq_handler()`: chained handler for the SoC interrupt controller.
- `plat_irq_dispatch()`: top-level MIPS interrupt dispatcher.
- `intc_of_init()`: DT init callback creating the IRQ domain and chained handler.

## Control flow
`arch_init_irq()` calls `of_irq_init()` with both CPU and Ralink interrupt-controller init descriptors. `intc_of_init()` optionally reads a custom register map from DT, maps the parent IRQ and MMIO range, disables all lines, routes all SoC interrupts to CPU HW0, creates a legacy IRQ domain covering 32 SoC interrupts starting at base 8, globally enables the controller, installs `ralink_intc_irq_handler()` as the chained handler, and records IRQ 9 as the performance-counter interrupt. At runtime, `plat_irq_dispatch()` inspects MIPS CP0 pending bits and forwards timer, FE, WiFi, PCI, or chained INTC interrupts to `do_IRQ()`. The chained handler reads `STATUS0`, handles the first set bit through the IRQ domain, or reports a spurious interrupt.

## Dependencies
- OF IRQ/address translation, Linux IRQ-domain APIs, and MIPS CP0 interrupt helpers.
- Common Ralink boot code for DT setup before this runs.

## Integration points
- Supplies `arch_init_irq()`, `plat_irq_dispatch()`, `get_c0_compare_int()`, and exported `get_c0_perfcount_int()` for legacy Ralink SoCs.
- Depends on DT nodes compatible with `"ralink,rt2880-intc"` and `"mti,cpu-interrupt-controller"`.

## Risks
- The chained handler only services the first pending bit from `STATUS0`; repeated pending bits rely on retriggering/redispatch behavior.
- Missing or incorrect DT register maps or parent IRQs cause panic-level failures.
- Global `ioport_resource`-style safety does not exist here; wrong routing bits could black-hole all interrupts.

## Test/build signals
- Boot logs can show `intc: using register map from devicetree` when the DT override is present.
- Working timer, PCI, WiFi, FE, and SoC peripheral interrupts validate both `plat_irq_dispatch()` and the IRQ domain wiring.
