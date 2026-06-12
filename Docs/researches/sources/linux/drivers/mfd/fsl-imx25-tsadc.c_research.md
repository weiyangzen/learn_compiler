# Research: sources/linux/drivers/mfd/fsl-imx25-tsadc.c

## Purpose
This file is the MFD parent for the Freescale i.MX25 touchscreen/ADC block. It maps the shared register block, configures the ADC clock and power/reset bits, creates a two-entry IRQ domain for touchscreen and generic ADC interrupts, and populates child devices from device tree.

## Important APIs/Data Structures
- `mx25_tsadc_regmap_config` defines a small 32-bit MMIO regmap.
- `struct mx25_tsadc` fields used here include `regs`, `clk`, and `domain`.
- `mx25_tsadc_irq_handler()` demultiplexes parent status bits to child IRQs 0 and 1.
- `mx25_tsadc_domain_ops` maps domain IRQs to the dummy chip and `handle_level_irq`.
- `mx25_tsadc_setup_clk()` calculates and writes the ADC clock divider.

## Control Flow
Probe allocates state, maps IO memory, initializes regmap, gets the `ipg` clock, programs the ADC divider below the documented maximum, enables/reset the block, selects power-save mode with internal reference enabled, sets up the IRQ domain and chained handler, stores driver data, and populates child nodes. Remove clears the chained handler and removes the IRQ domain.

## Dependencies
- Platform resources, clock framework, regmap MMIO, IRQ domain/chained IRQ APIs, OF platform population, and `linux/mfd/imx25-tsadc.h` register definitions.

## Integration Points
- Device tree compatible `fsl,imx25-tsadc`.
- Child touchscreen and ADC drivers consume the regmap and IRQ domain through the parent device.
- Parent IRQ status bits `MX25_TGSR_GCQ_INT` and `MX25_TGSR_TCQ_INT` map to distinct child interrupt lines.

## Risks
- Clock divider math assumes the IPG clock is available and high enough for the subtraction path.
- IRQ status is read but not explicitly acknowledged in this file, so child drivers or hardware behavior must clear conditions.
- Failure after IRQ setup needs explicit cleanup because the IRQ domain is not devm-managed.

## Test/Build Signals
- Build signal is the platform driver alias `mx25-tsadc`.
- Runtime probe should not log regmap or clock acquisition failures.
- Touchscreen and ADC conversions should trigger distinct child IRQs through the domain.
