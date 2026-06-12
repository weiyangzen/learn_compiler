# Research: sources/linux/drivers/iio/adc/rn5t618-adc.c

## Purpose

This file implements the RICOH RN5T618 PMIC ADC as an IIO driver. It exposes current and voltage channels, supports raw and average raw conversion modes, returns scale factors from fixed channel ratios, and maps selected channels to the RN5T618 power driver.

## Important APIs/Data Structures

- `struct rn5t618_adc_data` stores device, parent PMIC pointer, conversion completion, and ADC IRQ.
- `enum rn5t618_channels` lists LIMMON, VBAT, VADP, VUSB, VSYS, VTHM, AIN1, and AIN0.
- `rn5t618_ratios[]` holds per-channel numerator/denominator scaling against a 2500 mV reference.
- `rn5t618_adc_iio_channels[]` defines IIO current/voltage channels with raw, average raw, and scale attributes.
- `rn5t618_maps[]` maps VADP and VUSB to the `rn5t618-power` consumer.

## Control Flow

Probe gets the RN5T618 parent state, resolves the ADC regmap IRQ, initializes completion, stops any auto-conversion, requests the threaded ADC IRQ, registers IIO maps, and registers the IIO device. A read of scale returns the fixed reference voltage multiplied by the channel ratio over 4095. Raw or average raw reads select the channel, enable ADC end interrupt, toggle average mode according to the requested mask, start a single conversion with `GODONE`, wait up to 500 ms for IRQ completion, then read the 12-bit result from the channel data registers.

## Dependencies

The driver depends on the RN5T618 MFD core, parent regmap and regmap IRQ data, IIO core, IIO maps, and the platform device named `rn5t618-adc`. It uses RN5T618 register definitions from `linux/mfd/rn5t618.h`.

## Integration Points

It is a child of the RN5T618 MFD and exports IIO channels to both generic sysfs users and the RN5T618 power-supply driver through map entries for adapter and USB voltage. The IRQ handler clears threshold IRQ status registers as well as conversion-end status before completing direct conversions.

## Risks

The driver has no polling fallback, so probe fails if the ADC IRQ cannot be resolved. It globally stops auto-conversion at probe, which may affect other firmware expectations. The source snapshot shows `.indexed = 1.` in the channel macro, which is syntactically suspicious and should be checked during build. Scale values assume a 12-bit full-scale denominator of 4095 and fixed reference voltage.

## Test/Build Signals

Build with RN5T618 MFD, regmap IRQ, and IIO support. Runtime tests should read raw and average raw values for all eight channels, verify scale attributes, confirm VADP/VUSB IIO maps are available to `rn5t618-power`, and test timeout behavior by masking or withholding the ADC-end IRQ.
