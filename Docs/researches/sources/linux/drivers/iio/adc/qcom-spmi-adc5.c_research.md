# Research: sources/linux/drivers/iio/adc/qcom-spmi-adc5.c

## Purpose

This file implements Qualcomm PMIC ADC5, ADC7, and ADC rev2 SPMI user ADC peripherals as IIO processed-value ADC providers. It programs per-channel calibration, decimation, averaging, prescale, and hardware settle settings from firmware and uses hardware-calibrated scaling from `qcom-vadc-common`.

## Important APIs/Data Structures

- `struct adc5_channel_prop` stores channel ID, calibration method/value, decimation, PMIC SID for ADC7, prescale, settle time, averaging, scale function, and channel label.
- `struct adc5_chip` contains regmap/base, parsed channel/IIO arrays, completion, mutex, polling flag, and matched `struct adc5_data`.
- `adc5_chans_pmic[]`, `adc7_chans_pmic[]`, and `adc5_chans_rev2[]` describe supported channel metadata for different compatible strings.
- `adc5_data_pmic`, `adc7_data_pmic`, and `adc5_data_pmic_rev2` provide full-scale codes, decimation tables, settle tables, channel tables, and the correct `iio_info`.
- `adc5_info` and `adc7_info` differ mainly in conversion routine and fwnode xlate behavior.

## Control Flow

Probe gets the parent regmap and base `reg`, allocates state, parses child nodes, then requests an EOC IRQ or enables polling fallback for ADC5-compatible paths. Firmware parsing converts optional `qcom,decimation`, `qcom,pre-scaling`, `qcom,hw-settle-time`, `qcom,avg-samples`, and `qcom,ratiometric` into register selectors. ADC5 conversion bulk-reads configuration registers, modifies digital/averaging/channel/settle/enable/request fields, waits by IRQ or polling, then reads result bytes. ADC7 additionally writes the application SID, starts conversion through `ADC5_USR_CONV_REQ`, checks conversion fault status, and reads the same data registers. Processed reads call `qcom_adc5_hw_scale()`.

## Dependencies

The driver depends on parent SPMI PMIC regmap access, platform IRQs or polling, fwnode child nodes, dt-bindings for channel numbers, and `qcom-vadc-common` for scale and firmware-value translation. Compatible strings are `qcom,spmi-adc5`, `qcom,spmi-adc7`, and `qcom,spmi-adc-rev2`.

## Integration Points

It is an IIO provider for board/PMIC thermal, battery, charger, GPIO thermistor, and voltage consumers. ADC7 uses virtual fwnode channel IDs containing SID in the upper bits. The common scale helpers connect this driver to the same thermistor/die-temperature conversion logic used by VADC and Gen3 ADC.

## Risks

ADC5 and ADC7 have subtly different conversion sequencing and timeout behavior; ADC7 currently has no polling support. Firmware values must match the per-compatible decimation and settle tables or probe fails. Missing or unsupported channel-table entries can create channels with empty masks if the DT lists an unsupported ID. The source snapshot contains duplicated declarations in `adc5_configure()` and a duplicated `ADC5_GPIO3_100K_PU` table line, both of which are build-quality signals to check.

## Test/Build Signals

Build with Qualcomm SPMI PMIC regmap, IIO, and `qcom-vadc-common`. Runtime validation should include processed reads for voltage, die-temperature, and thermistor channels; ADC7 virtual-channel fwnode xlate; IRQ and polling paths for ADC5; invalid `ADC5_USR_DATA_CHECK` rejection; and probe behavior for both older and rev2 full-scale code tables.
