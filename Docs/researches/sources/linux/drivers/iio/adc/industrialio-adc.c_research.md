# Research: sources/linux/drivers/iio/adc/industrialio-adc.c

## Purpose
This file provides a shared IIO ADC helper for allocating and populating single-ended channel specifications from firmware child nodes. It is support code rather than a hardware driver.

## Important APIs and Data Structures
The exported API is `devm_iio_adc_device_alloc_chaninfo_se()`. It takes a device, template `iio_chan_spec`, maximum channel ID, and output pointer for the allocated channel array. It returns the number of channels or a negative error.

## Control Flow
The helper asks `iio_adc_device_num_channels()` for the number of firmware-defined ADC channels. It rejects zero channels with `-ENOENT`, allocates a devm channel array, iterates named child nodes called `channel`, reads each `reg` property, bounds-checks it when `max_chan_id` is nonnegative, copies the template into the next array entry, and overwrites the `.channel` field with the firmware ID.

## Dependencies
The file depends on device-managed allocation, firmware property iteration, IIO ADC helper declarations in `linux/iio/adc-helpers.h`, and IIO channel structures.

## Integration Points
The symbol is exported in namespace `IIO_DRIVER` for ADC drivers that want common firmware channel parsing. It expects child nodes named `channel` and a `reg` property for each channel.

## Risks
The helper assumes the number from `iio_adc_device_num_channels()` matches the later named-child iteration. It only fills `.channel`; drivers needing scan indices, addresses, differential fields, or per-channel metadata must post-process or use another helper.

## Test and Build Signals
Build requires the ADC helper header and IIO core exports. Runtime validation for users of this helper should include no-channel, missing-reg, out-of-range, and valid multi-channel firmware node cases.
