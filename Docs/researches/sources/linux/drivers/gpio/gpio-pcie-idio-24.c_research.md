# Research: sources/linux/drivers/gpio/gpio-pcie-idio-24.c

## Purpose
This PCIe driver supports the ACCES PCIe-IDIO-24 family, exposing 24 FET outputs, 24 isolated inputs, and 8 TTL/CMOS configurable lines through gpio-regmap with regmap-irq change-of-state interrupt support.

## Important APIs/Data Structures
`struct idio_24_gpio` stores the device regmap, raw spinlock, and cached COS edge-type bits. Two regmaps are used: one for PLX PEX8311 interrupt control and one for IDIO-24 registers. `idio_24_regmap_irqs` describes IRQs for isolated inputs and TTL lines. `idio_24_reg_mask_xlate()` maps gpio-regmap bases and offsets to hardware registers/masks.

## Control Flow
Probe enables PCI, maps the PLX and device BARs, creates regmaps, resets the board, enables PLX local interrupt routing, registers a regmap IRQ chip, then registers a gpio-regmap chip with 56 named GPIOs. IRQ mask sync and set-type callbacks update `IDIO_24_COS_ENABLE` under raw spinlock.

## Dependencies
The driver depends on PCI, regmap, regmap-irq, gpio-regmap, raw spinlocks, and the PLX PEX8311 local interrupt routing register.

## Integration Points
The gpio-regmap layer supplies GPIO operations using `reg_dat_base`, `reg_set_base`, `reg_dir_out_base`, and the driver's custom translation function. The IRQ domain from `regmap_irq_get_domain()` is attached directly to the gpio-regmap configuration.

## Risks
TTL/CMOS lines share a direction bit, not per-line direction, so direction changes affect all TTL lines. Interrupt type cache uses one byte indexed by register offset; errors here affect groups of COS lines. PLX interrupt enablement is required before device interrupts can reach Linux.

## Test/Build Signals
Build requires `CONFIG_GPIO_REGMAP` and regmap IRQ support. Runtime tests should cover all supported PCI IDs, GPIO names and offsets, FET output writes, isolated input reads, TTL direction mode, COS rising/falling/both IRQ configuration, and board soft reset behavior.
