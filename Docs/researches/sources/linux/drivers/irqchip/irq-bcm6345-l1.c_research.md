# Research: sources/linux/drivers/irqchip/irq-bcm6345-l1.c

## Purpose
`irq-bcm6345-l1.c` implements a Broadcom BCM6345-style level-1 interrupt controller with per-CPU enable/status register blocks. It supports affinity by enabling each interrupt on only the selected CPU's register block.

## Important APIs/Data Structures
- `struct bcm6345_l1_chip` stores the shared lock, word count, domain, CPU mask, and per-CPU state.
- `struct bcm6345_l1_cpu` stores one CPU's register mapping, parent IRQ, and enable cache.
- `reg_enable()` and `reg_status()` account for endian-specific register packing.
- `bcm6345_l1_set_affinity()` migrates enabled interrupts between CPU blocks.

## Control Flow
Init allocates a chip, attempts per-CPU resource mapping and parent IRQ chaining for each possible CPU, records successfully initialized CPUs, then creates a one-cell linear domain. The chained handler scans each word, intersects status with enable, and dispatches set bits. Mask/unmask update the selected CPU's cached enable word under the shared lock.

## Dependencies
The driver depends on OF resources and interrupts, chained IRQs, cpumasks, SMP affinity helpers, raw MMIO, and irq domains.

## Integration Points
The compatible string `brcm,bcm6345-l1-intc` binds early through `IRQCHIP_DECLARE`. Child devices use one-cell hwirq specifiers.

## Risks
The error path can leave partially initialized CPU mappings if later CPU init fails but another CPU succeeds. Register order differs by endian. `cpu_for_irq()` assumes affinity intersects initialized CPUs.

## Test/Build Signals
Runtime signals include the registration log listing total IRQs and per-CPU parent IRQs, successful affinity changes, and no spurious child dispatch from unmapped status bits.
