# Research: sources/linux/drivers/iio/adc/mt6370-adc.c

## Purpose

This file implements the MediaTek/Richtek MT6370 charger ADC IIO driver. It exposes direct readings for charger bus/system/battery voltages, TS battery voltage, input/battery currents, charger VDDP, and junction temperature.

## Important APIs/Data Structures

- `struct mt6370_adc_data` stores the parent regmap, mutex, device pointer, and vendor ID.
- `mt6370_adc_channels[]` defines nine IIO channels with raw/scale support and offset support for junction temperature.
- `mt6370_adc_read_channel()` starts a single conversion by writing `MT6370_REG_CHG_ADC`, polls the start bit clear, and reads the big-endian result.
- `mt6370_adc_read_scale()` computes channel scale, including current-scale variants based on vendor ID and charger current-limit registers.
- `mt6370_get_vendor_info()` reads `MT6370_REG_DEV_INFO` to classify scale behavior.

## Control Flow

Probe obtains the parent regmap, allocates the IIO device, initializes the ADC mutex, reads vendor information, resets the ADC control register to zero, and registers direct-mode IIO channels. Raw reads are serialized, select the channel address in `MT6370_ADC_IN_SEL_MASK`, set the start bit, wait 35 ms, poll until hardware clears the start bit, and read `MT6370_REG_ADC_DATA_H`. Scale reads return fixed voltage/temperature scales or inspect charger current registers to choose current scales.

## Dependencies

- Parent MFD regmap.
- IIO core for direct mode and labels.
- DT binding channel IDs from `dt-bindings/iio/adc/mediatek,mt6370_adc.h`.
- Regmap polling and raw big-endian reads.
- OF compatible `mediatek,mt6370-adc`.

## Integration Points

This driver is a platform child under the MT6370/RT5081 family. It integrates with charger state by reading `CHG_CTRL3` for IBUS and `CHG_CTRL7` for IBAT scaling. It also uses the vendor field to distinguish RT5081/RT5081A/MT6370 scale constants from default values.

## Risks

- Current scale depends on live charger current-limit configuration, so changing AICR/ICHG concurrently can change interpretation of raw data.
- All conversions share one control register; concurrent access is guarded by `adc_lock`.
- The driver reports a global `-20` offset for all channels that request offset, but only TEMP_JC includes the offset bit in its channel spec.
- Poll timeout is tied to `ADC_CONV_TIME_MS * 3`; slow hardware or bus stalls will surface as conversion failures.

## Test/Build Signals

Compile with IIO, regmap, and MT6370 DT bindings. Runtime tests should verify probe on `mediatek,mt6370-adc`, label strings, raw reads for each ADC address, vendor-dependent IBUS/IBAT scales, temperature offset exposure only on TEMP_JC, and failure handling when the ADC start bit does not clear.
