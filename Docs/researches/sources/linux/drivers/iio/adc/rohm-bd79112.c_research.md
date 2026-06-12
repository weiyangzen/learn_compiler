# Research: sources/linux/drivers/iio/adc/rohm-bd79112.c

## Purpose

This file implements the ROHM BD79112 signal monitoring hub as a combined IIO ADC and GPIO driver over SPI. Pins not assigned as ADC channels are registered as GPIOs, while selected ADC channels expose raw 12-bit readings and scale from the VDD regulator.

## Important APIs/Data Structures

- `struct bd79112_data` owns SPI device, regmap, device pointer, GPIO chip, valid GPIO mask, VREF millivolts, optimized SPI messages, and DMA-aligned transfer buffers.
- Custom regmap callbacks `bd79112_reg_read()` and `bd79112_reg_write()` implement the BD79112 two-phase SPI read and single-phase write protocol.
- GPIO helpers translate pin offsets to GPI/GPO enable and value registers using `GET_GPI_EN_REG`, `GET_GPO_EN_REG`, `GET_GPI_VAL_REG`, and `GET_GPO_VAL_REG`.
- `bd79112_chan_template` and `devm_iio_adc_device_alloc_chaninfo_se()` create firmware-selected ADC channels.
- `bd79112_gpio_chip` exposes direction, get/set, set_multiple, and valid-mask callbacks.

## Control Flow

Probe allocates IIO state, initializes custom regmap, enables and reads `vdd`, enables `iovdd`, prepares optimized SPI read/write messages, then allocates ADC channel specs from firmware. If ADC channels exist, it names them from the datasheet table, clears all GPIO-enable registers so selected pins act as ADC inputs, and registers IIO. It then computes the complement pin mask and registers all remaining pins as GPIO inputs by default. ADC reads call regmap on the channel number and return raw code; scale returns VDD millivolts with log2 denominator 12. GPIO operations manipulate input/output enable and output value registers through regmap.

## Dependencies

The driver depends on SPI, regmap with custom bus callbacks, `vdd` and `iovdd` regulators, IIO ADC helper allocation, and gpiolib. It matches `rohm,bd79112` and SPI ID `bd79112`.

## Integration Points

It bridges two Linux subsystems: IIO for analog inputs and gpiolib for non-ADC pins. Firmware ADC channel allocation determines the GPIO valid mask; runtime pin mux changes between ADC and GPIO are intentionally not supported. Regmap caching is enabled with volatile ADC/GPI ranges and write restrictions for read-only data ranges.

## Risks

ADC and GPIO roles are fixed at probe; external register writes can invalidate the driver's valid-mask assumptions. ADC status flag bit 14 indicates a read from a pin configured as GPIO, but `bd79112_read_raw()` returns the raw register value without masking or warning, so consumers may see status bits mixed into data if mux state is wrong. GPIO register bank ordering is non-obvious and offset helpers must remain correct. The source snapshot contains a duplicated `regmap_read()` in `bd79112_gpio_dir_get()`, which is harmless if syntactically valid but worth cleanup review.

## Test/Build Signals

Build with SPI, regmap, IIO ADC helpers, regulators, and gpiolib. Runtime tests should cover no-ADC-channel GPIO-only registration, mixed ADC/GPIO firmware configuration, raw and scale ADC reads, GPIO input/output direction changes, `set_multiple()` across register banks, regulator-provided VREF scale, and SPI protocol traces for two-phase reads.
