# Research: sources/linux/drivers/iio/adc/qcom-spmi-iadc.c

## Purpose

This file implements Qualcomm SPMI PMIC IADC current measurement as an IIO current ADC driver. It exposes internal and external sense-resistor current channels and calibrates gain/offset before serving raw current values.

## Important APIs/Data Structures

- `struct iadc_chip` stores regmap/base, internal/external sense resistor values, offset channels, gain code, polling mode, completion, and mutex.
- Register helpers `iadc_read()` and `iadc_write()` access one-byte SPMI registers relative to the peripheral base.
- `iadc_update_offset()` reads calibration channels for reference gain, internal offset, and external offset.
- `iadc_channels[]` exposes `INTERNAL_RSENSE` and `EXTERNAL_RSENSE` as IIO current channels with raw and scale attributes.
- `iadc_info` provides `read_raw`.

## Control Flow

Probe allocates IIO state, gets the parent regmap and base address, checks peripheral type/subtype/revision, reads external sense resistor from device tree, derives internal sense resistor from the PMIC nominal-rsense register, resets the peripheral, requests EOC IRQ or falls back to polling, calibrates gain/offset, then registers two IIO channels. A raw read locks the device, configures the requested channel with default decimation/settle/averaging and trim enabled, starts conversion, waits by IRQ plus status poll or direct polling, reads the 16-bit code, disables the ADC, subtracts the calibrated offset, converts ADC code into sense voltage using `IADC_REF_GAIN_MICRO_VOLTS`, divides by gain delta and sense resistance, and returns microamps.

## Dependencies

The driver depends on the parent SPMI PMIC regmap, optional IRQ, OF `reg`, optional `qcom,external-resistor-micro-ohms`, Linux IIO, completions, and PM wakeup helpers. It matches `qcom,spmi-iadc`.

## Integration Points

It provides current readings to IIO consumers such as power/charger code. Wake behavior differs by IRQ availability: IRQ mode enables the EOC IRQ as a wake source, while polling mode initializes device wakeup without an IRQ. Calibration channels are internal hardware channels and are not exposed as IIO channels.

## Risks

External resistor value must be nonzero; missing DT defaults to the ideal internal-rsense value for the external channel. If gain equals an offset code, calibration fails to avoid division by zero. Conversion math uses signed intermediate values after subtracting offsets, so offset/gain ordering is important. The source snapshot includes a duplicated `if (sta1 == IADC_STATUS1_EOC)` line in the poll loop; it should be checked for syntactic validity in the compiled source.

## Test/Build Signals

Build with Qualcomm SPMI PMIC and IIO support. Runtime checks should include successful revision detection, internal-rsense derivation from `IADC_NOMINAL_RSENSE`, offset calibration on probe, both IIO current channels returning plausible microamp values, and timeout/error logging when EOC never arrives.
