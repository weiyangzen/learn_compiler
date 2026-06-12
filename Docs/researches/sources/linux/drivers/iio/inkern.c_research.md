# Research: sources/linux/drivers/iio/inkern.c

## Purpose
`inkern.c` implements the in-kernel IIO consumer API. It lets kernel consumers resolve `struct iio_channel` objects either from firmware `io-channels` references or from legacy board-file `struct iio_map` tables, then exposes typed helpers for reading, scaling, writing, querying available values, and accessing channel labels or extension attributes.

## Important APIs/data structures
- `struct iio_map_internal` wraps a public `struct iio_map` with the provider `struct iio_dev` and links it into the global `iio_map_list`.
- `iio_map_array_register()`, `iio_map_array_unregister()`, and `devm_iio_map_array_register()` maintain legacy consumer-to-provider maps under `iio_map_list_lock`.
- `fwnode_iio_channel_get_by_name()`, `iio_channel_get()`, `iio_channel_get_all()`, and their devm variants allocate consumer channel handles and hold provider device references.
- `iio_read_channel_raw()`, `iio_read_channel_processed_scale()`, `iio_read_channel_attribute()`, `iio_read_avail_channel_attribute()`, min/max helpers, and write helpers dispatch into the provider's `struct iio_info` operations.
- `iio_multiply_value()` converts IIO return formats into integer values and is exported to the `IIO_UNIT_TEST` namespace.
- Extension helpers `iio_get_channel_ext_info_count()`, `iio_read_channel_ext_info()`, `iio_write_channel_ext_info()`, and `iio_read_channel_label()` expose channel metadata to in-kernel users.

## Control flow
Map registration allocates one internal list entry per map and rolls back all entries for the device if allocation fails. Channel lookup first tries firmware references on the device fwnode; named lookup consults `io-channel-names`, translates `io-channels` through the provider's `fwnode_xlate` callback or the simple index translator, and walks parent nodes only when `io-channel-ranges` permits inheritance. If firmware lookup reports no mapping, `iio_channel_get()` falls back to the global legacy map list.

Read paths take the provider opaque `info_exist_lock`, verify `indio_dev->info` still exists, validate channel info masks, and call `read_raw_multi()` or `read_raw()`. Processed reads either use `IIO_CHAN_INFO_PROCESSED` directly or read raw, optional offset, and scale before applying consumer scaling. Available-value helpers ask `read_avail()` and derive min/max from `IIO_AVAIL_RANGE` or integer lists. Write paths similarly validate that the provider implements `write_raw()`.

## Dependencies
The file depends on the IIO core headers for `struct iio_dev`, `struct iio_channel`, channel specs, and `struct iio_info`; on firmware node APIs for `io-channels`; on the IIO bus for `bus_find_device_by_fwnode()`; and on cleanup guards, mutexes, lists, allocation helpers, and unit constants.

## Integration points
Providers register maps or firmware-visible channels, while consumers such as power, thermal, battery, and sensor drivers use these exported symbols to acquire and read channels. The code also integrates with device-managed cleanup, fwnode/DT/ACPI lookup, IIO provider lifetime management through `iio_device_get()`/`iio_device_put()`, and provider callbacks in `struct iio_info`.

## Risks
Lifetime correctness depends on every successful channel acquisition being paired with release, including arrays terminated by a null `indio_dev`. Firmware lookup intentionally distinguishes `-ENODEV`, `-ENOENT`, `-EINVAL`, and `-EPROBE_DEFER`; changing that behavior can break fallback and deferred probing. Processed conversion truncates fractional offsets and integer-overflow risk is concentrated around `raw64 * scale` and `multiplier * val`. Extension-info reads require page-aligned buffers, and all provider callbacks must remain valid under `info_exist_lock`.

## Test/build signals
Build coverage comes from IIO core and consumer drivers linking against the exported GPL symbols. Useful runtime signals are successful firmware and map-based channel acquisition, correct deferred probing when providers are absent, balanced release without reference leaks, expected raw/processed scale values, and unit coverage for `iio_multiply_value()` return-format handling.
