# Research: sources/linux/drivers/iio/adc/sc27xx_adc.c

## Purpose

This file implements the Spreadtrum/Unisoc SC27xx PMIC ADC IIO driver. It exposes 32 voltage channels with raw or processed readings, per-channel scale selection, NVMEM-based calibration, PMIC regmap control, and hardware spinlock protection for shared ADC access.

## Important APIs and Data Structures

- `struct sc27xx_adc_data` stores parent regmap, base offset, mutex, hardware spinlock, optional VREF regulator, per-channel scale table, IRQ number, and variant data.
- `struct sc27xx_adc_variant_data` captures PMIC-specific module/clock registers, scale field encoding, calibration graphs, scale initialization, ratio lookup, and VREF-switching behavior.
- Linear graph data and `sc27xx_adc_scale_calibration()` convert NVMEM calibration cells into ADC graph points.
- Variant ratio functions map channel and scale to voltage divider ratios.
- `sc27xx_adc_read()` performs the protected ADC transaction.

## Control Flow

Probe obtains match data, gets the parent PMIC regmap, reads the ADC base from `reg`, gets the IRQ and hardware spinlock ID, optionally gets `vref`, initializes default channel scales, enables the ADC module and clocks, calibrates big and small scale graphs from NVMEM, registers a disable action, and registers the IIO device. A read locks the driver mutex, obtains the raw hardware spinlock, optionally raises VREF to 3.5 V for SC2721 channels 30/31, enables the ADC, clears interrupt state, programs channel and scale, starts one 12-bit conversion, polls raw interrupt status, reads data, disables the ADC, restores VREF to 2.8 V when needed, releases the spinlock, and returns raw or processed voltage.

## Dependencies

The driver depends on a parent regmap, hardware spinlock framework, NVMEM consumers, regulators, platform device resources, IIO core, mutexes, and regmap polling. Although it obtains an IRQ number, conversion completion is handled by polling `SC27XX_ADC_INT_RAW`.

## Integration Points

OF compatibles are `sprd,sc2731-adc`, `sprd,sc2730-adc`, `sprd,sc2721-adc`, and `sprd,sc2720-adc`. The device must live under a PMIC providing a regmap. Device tree supplies the base address via `reg` and a hardware spinlock reference. IIO exposes 32 channels, processed voltage for most channels, raw for channel 20, and writable `scale` attributes.

## Risks

Calibration graph variables are global and are modified during enable, so multiple instances or variant mixing would share calibrated state. Scale writes are accepted without validating the variant's legal range. Hardware spinlock timeout or regulator voltage restore failure can affect other PMIC users. Processed voltage depends on variant-specific ratio tables, so channel mapping mistakes are hard to detect by generic tests. The IRQ resource is required but not actively requested.

## Test and Build Signals

Build with REGMAP, HWSPINLOCK, NVMEM, regulator, and IIO support. Runtime tests should cover all compatibles, missing parent regmap, missing hwspinlock, NVMEM calibration absence or malformed cells, processed conversion on calibrated channels 1 and 5, special VREF handling on SC2721 channels 30/31, scale writes, raw channel 20, conversion timeout, and cleanup disabling module clocks.
