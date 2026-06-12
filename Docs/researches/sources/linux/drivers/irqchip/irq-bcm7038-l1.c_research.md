# Research: sources/linux/drivers/irqchip/irq-bcm7038-l1.c

## Purpose
`irq-bcm7038-l1.c` implements Broadcom BCM7038-style set-top-box level-1 interrupt controllers. It supports per-CPU register blocks, forwarding masks, optional MIPS SMP affinity, and syscore suspend/resume wake handling.

## Important APIs/Data Structures
- `struct bcm7038_l1_chip` stores masks, domain, per-CPU blocks, forwarding mask, affinity table, and optional wake state.
- `struct bcm7038_l1_cpu` stores one register mapping and mask cache.
- `l1_readl()` and `l1_writel()` handle big-endian MIPS IO.
- `bcm7038_l1_irq_chip` provides mask/unmask, optional affinity, and optional wake callbacks.

## Control Flow
Probe maps one register block per possible CPU until unavailable, initializes hardware masks from `brcm,int-fwd-mask`, chains each parent IRQ, creates a linear domain, and registers syscore PM hooks if enabled. Runtime handling selects the current CPU's block on MIPS SMP or CPU0 otherwise, reads status masked by software cache, and dispatches all pending bits. Map rejects hwirqs reserved for forwarding.

## Dependencies
The driver depends on platform irqchip probing, OF resources, chained IRQs, syscore PM, MIPS endian/SMP behavior, and irq domains.

## Integration Points
The compatible string `brcm,bcm7038-l1-intc` creates a platform irqchip. The `brcm,int-fwd-mask` property reserves interrupts forwarded elsewhere; `brcm,irq-can-wake` enables parent wake.

## Risks
Affinity is compiled only for MIPS SMP. PM uses a global list because generic-chip callbacks are not available. Forwarded interrupts must not be mapped as children.

## Test/Build Signals
Runtime signals include the registration log, correct masking of forwarded lines, successful suspend wake mask programming, and delivery from the expected CPU register block.
