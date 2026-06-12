# Research: sources/linux/drivers/irqchip/irq-bcm2836.c

## Purpose
`irq-bcm2836.c` implements the BCM2836 local interrupt controller used on Raspberry Pi 2-class systems. It handles per-CPU local timer, mailbox/IPI, GPU fast, and PMU fast interrupts, and configures local timer frequency registers.

## Important APIs/Data Structures
- `struct bcm2836_arm_irqchip_intc intc` stores base MMIO and the local domain.
- Separate `irq_chip` instances model timer, PMU, GPU, dummy mailbox, and IPI operations.
- `bcm2836_map()` assigns per-CPU handlers by hardware IRQ number.
- `ipi_domain` and `bcm2836_arm_irqchip_ipi` provide SMP IPI support.

## Control Flow
Init maps local registers, programs timer frequency scaling, creates a wired domain, sets up optional SMP IPI domain, and installs `bcm2836_arm_irqchip_handle_irq()`. The root handler reads the current CPU's pending register and dispatches the first set bit. SMP setup maps mailbox0 as a mux interrupt, allocates 32 IPI hwirqs, installs a chained mailbox handler, and registers CPU hotplug callbacks to mask/unmask mailbox delivery.

## Dependencies
The file depends on BCM2836 register definitions from `linux/irqchip/irq-bcm2836.h`, SMP/hotplug APIs, irq domains, per-CPU IRQ handling, and ARM exception entry.

## Integration Points
The compatible string `brcm,bcm2836-l1-intc` installs this as the root local controller. The armctrl controller can feed GPU interrupts separately.

## Risks
Most IRQs are per-CPU and must be manipulated on the correct CPU. GPU mask/unmask callbacks are intentionally empty. The handler only services one pending local bit per entry.

## Test/Build Signals
Runtime signals include working local architected timers, functioning SMP IPIs via `set_smp_ipi_range()`, PMU interrupts on the selected CPU, and correct CPU hotplug mailbox masking.
