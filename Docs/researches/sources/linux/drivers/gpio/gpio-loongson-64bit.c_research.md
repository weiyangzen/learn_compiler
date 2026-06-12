# Research: sources/linux/drivers/gpio/gpio-loongson-64bit.c

## Purpose
This driver supports newer 64-bit Loongson GPIO controllers across multiple SoC/chipset variants. It handles both bit-control and byte-control register layouts, optional reset deassertion, optional GPIO-to-IRQ mapping, and a full gpio IRQ chip for LS2K0300.

## Important APIs/Data Structures
`struct loongson_gpio_chip_data` describes variant labels, mode, register offsets, interrupt offsets/count, parent handler, and IRQ chip. `struct loongson_gpio_chip` stores the generic chip, lock, base, and matched data. Important callbacks include byte-mode GPIO direction/get/set helpers, `loongson_gpio_to_irq`, IRQ ack/mask/unmask/set_type, LS2K0300 chained handler, and variant-data tables for OF/ACPI.

## Control Flow
Probe obtains match data, maps resource 0, optionally deasserts reset, and calls `loongson_gpio_init`. Bit-control variants use `gpio_generic_chip_init`; byte-control variants install custom byte-offset callbacks. If a full IRQ chip is present, parent IRQs are collected and hardware interrupts cleared; otherwise variants with `inten_offset` expose a `to_irq` mapping.

## Dependencies
It depends on platform resources, OF/ACPI match data, reset controls, generic GPIO helpers, irqchip helpers, and raw byte/word MMIO operations.

## Integration Points
The driver matches many `loongson,*-gpio` compatibles and ACPI IDs `LOON0002` through `LOON000F`. It registers at `postcore_initcall` so GPIOs are available early in boot.

## Risks
Mode-specific register semantics differ significantly; wrong match data can make direction/value accesses hit the wrong offsets. `to_irq` enables interrupt bits as a side effect. LS2K0300 status may be set even when disabled, so its handler checks both status and enable registers.

## Test/Build Signals
Build signals include OF and ACPI match tables plus reset-controller support. Runtime tests should cover every variant data entry, bit- and byte-control GPIO operation, reset deassertion, LS2K0300 IRQ trigger programming including dual-edge, parent IRQ collection, and `to_irq` side effects.
