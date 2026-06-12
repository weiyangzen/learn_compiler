# Research: sources/linux/drivers/hwmon/iio_hwmon.c

## Purpose

`iio_hwmon.c` is a bridge driver that exposes Industrial I/O channels as hwmon sysfs attributes. It consumes all IIO channels associated with a platform device, maps supported IIO channel types to hwmon input names, optionally adds label attributes, and registers one hwmon device with generated attribute groups.

## Important APIs and Data Structures

- `struct iio_hwmon_state` stores the acquired `struct iio_channel` array, channel count, generated attribute group, group list, and attribute pointer array.
- `iio_hwmon_read_val()` reads a processed IIO channel value and returns it through a hwmon input file.
- `iio_hwmon_read_label()` delegates label reads to `iio_read_channel_label()`.
- `iio_hwmon_probe()` owns channel acquisition, attribute generation, name selection, and hwmon registration.
- The OF match table binds compatible `iio-hwmon`.

## Control Flow

Probe calls `devm_iio_channel_get_all()` to acquire all channels. `-ENODEV` is converted to `-EPROBE_DEFER`, allowing the IIO provider to appear later. The driver counts channels by walking until `indio_dev` is null, allocates enough attribute slots for one input and one optional label per channel, and then iterates each channel.

For every supported channel type, it chooses a hwmon prefix and index: `in`, `temp`, `curr`, `power`, or `humidity`. It creates a read-only `<prefix><n>_input` file using `iio_hwmon_read_val()`. It then probes whether the channel has a label by calling `iio_read_channel_label()` into a temporary page buffer; if successful, it adds a matching `<prefix><n>_label` file.

The hwmon device name comes from the firmware node path, sanitized by replacing `-` with `_`; without a firmware node it falls back to `iio_hwmon`. Registration uses `devm_hwmon_device_register_with_groups()`.

## Dependencies

- IIO consumer APIs for channel lookup, type discovery, processed reads, scaled power reads, and labels.
- hwmon group registration.
- Platform driver and OF binding infrastructure.
- Devres allocation for channel state, attributes, names, and temporary page allocation.

## Integration Points

- Maps `IIO_VOLTAGE` to `inN_input`, `IIO_TEMP` to `tempN_input`, `IIO_CURRENT` to `currN_input`, `IIO_POWER` to `powerN_input`, and `IIO_HUMIDITYRELATIVE` to `humidityN_input`.
- For power channels, it calls `iio_read_channel_processed_scale(chan, &result, 1000)` to convert IIO milliwatt-style readings to hwmon microwatts.
- Device-tree users instantiate this bridge with compatible `iio-hwmon` and IIO channel references.

## Risks

- The code assumes IIO processed units and hwmon base units match for supported types, except for explicit power scaling. New channel types or provider behavior can violate this assumption.
- Unsupported IIO channel types cause probe failure with `-EINVAL`, so one unexpected channel can prevent all channels from being exposed.
- Label detection calls the provider during probe; providers with expensive or side-effecting label callbacks could affect probe behavior.
- Dynamic attribute generation depends on channel order, so sysfs numbering can change if firmware channel lists change.

## Test and Build Signals

- Build requires IIO consumer and hwmon support.
- Probe deferral when channels are missing is expected and should not be treated as a hard failure.
- Functional testing can use an IIO provider with voltage, temperature, current, power, and humidity channels, then verify sysfs names, optional labels, and power unit conversion.
- Regression checks should include an unsupported channel type and missing provider path.
