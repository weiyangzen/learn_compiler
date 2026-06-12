# Research: sources/linux/drivers/iio/accel/kxsd9.c

## Purpose
This file implements the shared IIO core for the Kionix KXSD9 3-axis accelerometer and auxiliary voltage channel. It handles channel definitions, raw reads, scale control, triggered buffering, regulator-backed power sequencing, mount matrix exposure, and runtime PM.

## Important APIs/Data Structures
`struct kxsd9_state` stores the parent device, regmap, mount matrix, VDD/IOVDD regulators, and cached full-scale setting. Exported APIs are `kxsd9_common_probe()`, `kxsd9_common_remove()`, and `kxsd9_dev_pm_ops`. The IIO surface is defined by `kxsd9_channels[]`, `kxsd9_info`, `kxsd9_buffer_setup_ops`, and `kxsd9_scan_masks[]`. Scale values are represented by `kxsd9_micro_scales[]` and `accel_scale_available`.

## Control Flow
Probe allocates an `iio_dev`, reads the mount matrix, obtains regulators, powers the chip, sets default 2g scale and 1000 Hz low-pass behavior, configures a triggered buffer, registers the IIO device, and enables autosuspended runtime PM. Direct reads call `pm_runtime_get_sync()`, fetch big-endian 12-bit samples through regmap, and then autosuspend. Buffer preenable holds runtime PM active; postdisable releases it. The trigger handler bulk reads X/Y/Z/AUX and pushes a timestamped scan. Remove unregisters/cleans the buffer, disables runtime PM, and powers down.

## Dependencies
The core depends on regmap, regulator bulk APIs, runtime PM, IIO direct mode, IIO triggered buffers, trigger consumers, sysfs attributes, and `kxsd9.h` for exported declarations.

## Integration Points
Bus-specific wrappers such as `kxsd9-spi.c` supply the regmap and call the exported common probe/remove functions. IIO userspace sees accelerometer raw/offset/scale attributes, an AUX voltage raw channel, a soft timestamp, and a mount matrix if firmware provides one.

## Risks
`kxsd9_write_raw()` returns early on invalid integer scale without putting runtime PM, which is a potential PM reference leak path. `kxsd9_common_probe()` ignores the return value of the initial `kxsd9_power_up(st)`, so early power/configuration failures can be deferred into later setup. The raw accelerometer channels are unsigned with a fixed offset of `-2048`, so consumers must apply offset correctly.

## Test/Build Signals
The file exports symbols in namespace `IIO_KXSD9` and declares module metadata. Useful validation signals include successful namespace linking from the SPI wrapper, regulator enable/disable behavior, raw reads for all four channels, accepted/rejected scale writes, buffer enable/disable, and runtime autosuspend/resume.
