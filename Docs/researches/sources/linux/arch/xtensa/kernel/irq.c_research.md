# Research: sources/linux/arch/xtensa/kernel/irq.c

## Purpose
- Implements Xtensa's built-in interrupt-controller glue: top-level IRQ entry, interrupt-domain translation and mapping, optional NMI statistics, and hotplug IRQ migration.

## Important APIs/Data Structures
- `do_IRQ()`, `arch_show_interrupts()`, `xtensa_irq_domain_xlate()`, `xtensa_irq_map()`, `xtensa_map_ext_irq()`, `xtensa_get_ext_irq_no()`, `init_IRQ()`, and `migrate_irqs()`.

## Control Flow
- `do_IRQ()` optionally checks for stack-overflow proximity and then dispatches through `generic_handle_domain_irq()`.
- Domain translation maps external interrupt specifiers onto internal interrupt numbers, while `xtensa_irq_map()` chooses the proper generic IRQ handler class based on Xtensa interrupt-type masks.
- `init_IRQ()` picks OF-based or legacy interrupt-chip init and then seeds IPIs on SMP systems; hotplug migration walks active IRQs and forces affinities away from an outgoing CPU when needed.

## Dependencies
- Depends on generic IRQ core headers, Xtensa PIC/MX irqchip backends, OF irqchip init, and `show_ipi_list()` from SMP support.

## Integration Points
- Connected directly to exception entry in `entry.S` and to platform or device-tree interrupt-controller setup.

## Risks
- IRQ type mapping and affinity migration are central correctness points; mistakes can leave interrupts undelivered, misclassified, or stranded on offline CPUs.

## Test/Build Signals
- Build signal is successful irqchip linkage for OF and legacy modes.
- Runtime signals are correct external interrupt routing, `/proc/interrupts` reporting, and IRQ migration during CPU hotplug.
