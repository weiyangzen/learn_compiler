# Research: sources/linux/drivers/iio/adc/mt6359-auxadc.c

## Purpose

This file implements a MediaTek PMIC AUXADC IIO driver shared by multiple PMIC variants: MT6357, MT6358, MT6359, MT6363, and MT6373. It exposes direct-mode ADC readings for voltage, current, temperature, resistance, external VIN inputs, and battery impedance-related channels depending on the matched chip data.

## Important APIs/Data Structures

- `struct mt6359_auxadc` is the runtime state: device, regmap, variant `chip_info`, lock, and timeout tracking.
- `struct mtk_pmic_auxadc_chan` describes request registers, ready bits, optional external GPIO selection, sample count, and resistance ratio scaling.
- `struct mtk_pmic_auxadc_info` holds per-PMIC channel arrays, register maps, reference voltage, reset behavior, SPMI/PWRAP selection, and optional impedance read callback.
- `MTK_PMIC_IIO_CHAN()` and `MTK_PMIC_ADC_CHAN()` build the IIO channel tables and conversion descriptors.
- `mt6359_auxadc_read_raw()` dispatches scale, normal ADC, VBAT, and IBAT reads.

## Control Flow

Probe reads variant match data, chooses the regmap parent differently for SPMI versus PMIC-wrapper devices, allocates an IIO device, initializes the mutex, optionally resets the AUXADC block, and registers variant-specific IIO channels. Normal raw reads are serialized with `adc_dev->lock`; external channels first configure `PMIC_AUXADC_SDMADC_CON0`, then `mt6359_auxadc_sample_adc_val()` writes the request bit, waits for the configured averaging time, polls the ready bit, reads the ADC register, and `mt6359_auxadc_read_adc()` stops sampling by clearing the request register. MT6357/MT6358 impedance readings enable autorepeat/DCM and read the impedance ADC slot; MT6359 starts `IMP0` conversion, polls readiness, stops conversion, then reads voltage/current registers.

## Dependencies

- IIO direct-mode core.
- Regmap supplied by either the PMIC wrapper parent or SPMI MFD parent.
- MediaTek MFD core and DT binding channel IDs from `dt-bindings/iio/adc/mediatek,*-auxadc.h`.
- `regmap_read_poll_timeout()`, `fsleep()`, and cleanup mutex guards.

## Integration Points

The OF match table maps compatible strings to chip-info blocks. The driver integrates under MediaTek PMIC MFD devices and uses variant register arrays rather than a single address map. The IIO labels are the channel `datasheet_name` strings. MT6363/MT6373 external VIN channels integrate with PMIC GPIO mux/pull-up selection before sampling. Battery impedance support is exposed through the same IIO raw interface for VBAT/IBAT on variants with a `read_imp` callback.

## Risks

- Register layout is highly variant-specific; a wrong compatible or regmap parent will produce incorrect reads.
- Timeout recovery depends on `timed_out`: the driver resets only after repeated `-ETIMEDOUT` and only on variants that support reset.
- `mt6359_auxadc_read_adc()` reports sampling success even if the stop write fails, relying on a future timeout/reset path.
- External VIN selection changes shared PMIC state; failures after selecting a channel can leave pull-up/channel state partially configured.
- Some reset bits are documented as unknown-purpose, increasing regression risk around reset sequences.

## Test/Build Signals

Build coverage should include platform driver compilation with regmap, MediaTek PMIC MFD, IIO, and the referenced DT bindings. Runtime signals include successful probe for each compatible, valid `label`, `raw`, and `scale` sysfs reads, normal timeout logging on forced invalid ready bits, reset after repeated timeouts, and VIN reads that select/deactivate external channels correctly on MT6363/MT6373 hardware.
