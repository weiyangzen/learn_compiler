# Research: sources/linux/arch/arc/kernel/mcip.c

## Purpose
Supports the ARC ARConnect/MCIP multicore block, including SMP IPI transport and the IDU common-interrupt distributor.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
For SMP, it probes MCIP features, installs per-CPU IPI/softirq IRQs, updates halt/debug masks, and sends or acknowledges IPIs through MCIP commands. For IDU, it configures routing, trigger type, affinity, masking, and chained dispatch for common external IRQs.

## Dependencies
- Includes: <linux/smp.h>, <linux/irq.h>, <linux/irqchip/chained_irq.h>, <linux/spinlock.h>, <soc/arc/mcip.h>, <asm/irqflags-arcv2.h>, <asm/setup.h>, <linux/irqchip.h>

## Integration Points
Supplies `plat_smp_ops` to `smp.c` and registers an irqchip for `snps,archs-idu-intc`. It relies on ARCv2 IRQ numbering and root-domain mappings from the core interrupt controller.

## Risks
Cross-CPU interrupt coalescing, raw-spinlocked command sequencing, and IDU affinity programming are all concurrency-sensitive. Bugs here tend to show up only on real SMP hardware.

## Test/Build Signals
Relevant when `CONFIG_ARC_MCIP` or SMP/IDU device-tree descriptions are enabled; exercised during multicore boot and common-IRQ delivery.
