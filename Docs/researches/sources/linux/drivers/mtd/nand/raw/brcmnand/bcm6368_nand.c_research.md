# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/bcm6368_nand.c

## Purpose
This file is the BCM6368-specific glue layer for the shared Broadcom NAND controller driver. It supplies SoC interrupt acknowledge and enable behavior for BCM6368-style interrupt registers, then delegates the controller implementation to `brcmnand.c`.

## Important APIs and Data Structures
`struct bcm6368_nand_soc` embeds `struct brcmnand_soc` and stores an interrupt-register base. Register definitions describe `BCM6368_NAND_INT`, status/enable masks, and interrupt bit meanings. The relevant hooks are `bcm6368_nand_intc_ack()` and `bcm6368_nand_intc_set()`.

## Control Flow
Probe allocates private state, maps the named resource `nand-int-base`, assigns `soc->ctlrdy_ack` and `soc->ctlrdy_set_enabled`, disables and acknowledges all interrupts, then calls `brcmnand_probe(pdev, soc)`. The shared remove and PM hooks come directly from the core.

The ack hook reads `BCM6368_NAND_INT`, checks the controller-ready status bit, writes back a status-only acknowledgement, and returns whether it handled an interrupt. The enable hook preserves status bits as non-acknowledged, then sets or clears the controller-ready enable bit.

## Dependencies
The file depends on platform/OF APIs, MMIO helpers, and `brcmnand.h`. It requires a device-tree node compatible with `brcm,nand-bcm6368` and a named `nand-int-base` resource.

## Integration Points
It registers platform driver `bcm6368_nand` and calls exported `brcmnand_probe()`, `brcmnand_remove()`, and `brcmnand_pm_ops`. The `brcmnand_soc` hooks are used by the core IRQ wrapper when SoC-specific interrupt routing exists.

## Risks
Interrupt register writes must avoid accidentally acknowledging unrelated status bits. The initial disable/ack sequence assumes the status mask write clears pending conditions. Missing or misnamed `nand-int-base` prevents probe before the core can inspect NAND resources.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND_BCM63XX`. Runtime signals include mapping `nand-int-base`, successful `brcmnand_probe()`, controller-ready interrupts being acknowledged through this glue, and proper suspend/resume via core PM ops.
