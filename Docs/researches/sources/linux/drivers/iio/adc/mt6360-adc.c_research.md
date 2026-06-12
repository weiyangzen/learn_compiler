# Research: sources/linux/drivers/iio/adc/mt6360-adc.c

## Purpose

This file implements the MediaTek/Richtek MT6360 PMU ADC IIO driver. It provides direct raw/scale/offset reads and a triggered-buffer path for charger, battery, USB, temperature, and thermistor-related ADC channels.

## Important APIs/Data Structures

- `struct mt6360_adc_data` stores the parent regmap, a device pointer, a mutex guarding the single ADC control path, and per-channel last-off timestamps.
- `mt6360_adc_channels[]` defines eleven ADC channels plus a soft timestamp.
- `mt6360_adc_read_channel()` performs serialized preferred-channel selection, ADC enable, wait, report polling, value extraction, and shutdown.
- `mt6360_adc_read_scale()` returns fixed channel scales, with IBUS scale adjusted by the input current limit register.
- `mt6360_adc_trigger_handler()` reads active channels and pushes buffered samples with timestamps.

## Control Flow

Probe obtains the parent regmap, allocates an IIO device, initializes state, calls `mt6360_adc_reset()` to clear idle time and leave the ADC block enabled with all channels off, installs a triggered buffer, and registers the IIO device. A raw read locks `adc_lock`, writes the preferred channel into `PMUADCRPT1`, enables the selected ADC channel through a big-endian raw write to `PMUADCCFG`, waits long enough to avoid stale conversions, polls `PMUADCRPT1` until the reported channel matches, reads the 16-bit report value, disables channel conversion while leaving the ADC block enabled, resets preferred channel to `NO_PREFER`, and unlocks.

## Dependencies

- Parent MFD regmap from `pdev->dev.parent`.
- IIO direct mode, triggered buffer, and trigger consumer helpers.
- Regmap raw big-endian access for 16-bit ADC enable/value fields.
- OF compatible `mediatek,mt6360-adc`.

## Integration Points

The driver is a platform child of the MT6360 PMU/MFD. Channel labels are exposed through `read_label()`, and buffered capture uses standard IIO active scan masks. The scale for IBUS integrates with charger configuration by reading `MT6360_REG_PMUCHGCTRL3`, so ADC current interpretation depends on the charger input-current-limit state.

## Risks

- There is only one ADC control set; missed locking would corrupt channel selection, so all conversion paths must use `adc_lock`.
- Conversion timing depends on `last_off_timestamps[]` and fixed waits to avoid background VBAT/TS users such as ZCV and Type-C OTP.
- Cleanup writes in `out_adc_conv` ignore return values, which can leave preferred-channel or ADC-enable state stale after an earlier error.
- Buffered reads call the same blocking conversion routine per active channel, so high scan counts can be slow.

## Test/Build Signals

Build the platform driver with IIO triggered-buffer support and regmap. Runtime checks should cover sysfs `raw`, `scale`, `offset`, and `label` reads for all channels, IBUS scale changes around the 400 mA AICR threshold, triggered-buffer capture with multiple scan masks, timeout behavior when report channel never matches, and reset path initialization during probe.
