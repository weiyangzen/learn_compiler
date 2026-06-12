# Research: sources/linux/drivers/mfd/sun4i-gpadc.c

## Purpose

This file is the Allwinner sunxi GPADC/temperature-sensor MFD core driver. It maps the register block, creates a regmap and regmap IRQ chip, selects variant-specific child cells, and registers IIO plus hwmon children.

## Important APIs/Data Structures

- `adc_resources[]` defines FIFO data and temperature data IRQ resources for the ADC child.
- `sun4i_gpadc_regmap_irq[]` and `sun4i_gpadc_regmap_irq_chip` map GPADC interrupt bits.
- `sun4i_gpadc_cells`, `sun5i_gpadc_cells`, and `sun6i_gpadc_cells` define variant child names plus `"iio_hwmon"`.
- `sun4i_gpadc_regmap_config` defines a 32-bit, 4-byte-stride MMIO regmap.
- `sun4i_gpadc_probe()` performs variant selection and setup.

## Control Flow

Probe matches the OF compatible to an architecture enum, chooses the matching MFD cell array, allocates state, maps MMIO, creates the regmap, disables all interrupts by writing `SUN4I_GPADC_INT_FIFOC`, obtains the platform IRQ, installs the regmap IRQ chip, and registers the selected child cells.

## Dependencies

The file depends on platform devices, OF matching, MMIO regmap, regmap IRQ, MFD core, and Allwinner GPADC definitions from `<linux/mfd/sun4i-gpadc.h>`.

## Integration Points

The driver binds to Allwinner A10, A13, and A31 touchscreen/GPADC compatibles. Variant-specific IIO child drivers receive IRQ resources, and the generic `iio_hwmon` child can expose IIO readings through hwmon.

## Risks

The architecture enum is stored through a pointer cast in OF match data; this is common but requires careful casting. Interrupts are disabled before regmap IRQ setup, so child drivers must enable what they need later. No explicit `platform_get_irq()` error check is present before passing the value to `devm_regmap_add_irq_chip()`.

## Test/Build Signals

Build should resolve Allwinner GPADC register and IRQ macros. Runtime signals include correct variant child name selection, disabled interrupts at probe, successful regmap IRQ chip setup, nested IRQ delivery to IIO children, and hwmon child creation.
