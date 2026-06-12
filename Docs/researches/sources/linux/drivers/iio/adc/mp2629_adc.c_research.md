# Research: sources/linux/drivers/iio/adc/mp2629_adc.c

## Purpose

This file implements the IIO ADC child driver for the Monolithic Power Systems MP2629 charger MFD. It exposes charger-related voltage and current measurements through IIO direct-mode channels and registers IIO consumer maps for the sibling `mp2629_charger` function.

## Important APIs/Data Structures

- `struct mp2629_adc` stores the parent-provided `regmap` and device pointer.
- `mp2629_channels[]` defines five indexed IIO channels: battery voltage, system voltage, input voltage, battery current, and input current.
- `mp2629_adc_maps[]` maps those channels to charger consumer names such as `mp2629-batt-volt`.
- `mp2629_read_raw()` implements `IIO_CHAN_INFO_RAW` and `IIO_CHAN_INFO_SCALE`.
- `mp2629_adc_probe()` enables continuous ADC conversion and registers the IIO maps/device.

## Control Flow

Probe allocates an IIO device, obtains the parent MFD data with `dev_get_drvdata(dev->parent)`, stores the shared regmap, and sets `MP2629_ADC_START | MP2629_ADC_CONTINUOUS` in `MP2629_REG_ADC_CTRL`. It then registers the map array, populates the IIO metadata, and registers the device. Raw reads perform a single `regmap_read()` from the channel address; the input-voltage channel masks off bit 7 before returning the integer sample. Scale reads return fixed per-channel scale values, including fractional current scales. Remove unregisters the IIO device and maps, then clears continuous/start bits.

## Dependencies

- Linux IIO core for direct-mode channel registration and `read_raw`.
- MP2629 MFD parent data from `<linux/mfd/mp2629.h>`.
- Regmap access to MP2629 registers.
- Platform driver binding via `mps,mp2629_adc`.

## Integration Points

The driver is an MFD child and depends on the MP2629 parent to create the platform device and provide `struct mp2629_data`. The IIO map array links ADC channels to the charger consumer, allowing the charger driver to retrieve measurements by name. Device tree matching uses the underscore-compatible string `mps,mp2629_adc`, and the platform driver name is `mp2629_adc`.

## Risks

- `dev_get_drvdata(dev->parent)` is assumed valid; probe does not explicitly check for missing parent data before dereferencing `ddata->regmap`.
- Error cleanup clears `MP2629_ADC_CONTINUOUS` and `MP2629_ADC_START` in separate regmap operations and ignores cleanup errors.
- Raw input voltage intentionally masks bit 7, so incorrect channel definitions could silently produce truncated data.
- All scales are hard-coded from the chip model; board-specific shunt or calibration data is not represented here.

## Test/Build Signals

Useful build coverage is compiling the `mp2629_adc` platform driver with IIO, regmap, and MP2629 MFD support. Runtime smoke tests should confirm probe enables ADC conversion, `iio_device_register()` succeeds, sysfs raw/scale reads return expected values, the charger consumer can resolve the registered maps, and remove clears ADC enable bits.
