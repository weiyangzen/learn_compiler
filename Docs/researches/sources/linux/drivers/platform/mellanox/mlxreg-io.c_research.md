# Research: sources/linux/drivers/platform/mellanox/mlxreg-io.c

## Purpose
`mlxreg-io.c` is a generic Mellanox/NVIDIA regmap I/O access driver. It converts platform-data register descriptions into hwmon sysfs attributes that can read or write single bits, bit fields, full registers, and multi-register read-only values.

## Important APIs and Data Structures
- The platform driver is named `mlxreg-io` and consumes `struct mlxreg_core_platform_data`.
- `struct mlxreg_io_priv_data` holds platform data, hwmon device, attribute arrays, regmap value size, and a mutex protecting user access.
- `mlxreg_io_get_reg()` is the central register translation helper for both show and store operations.
- `mlxreg_io_attr_show()` reads and formats an attribute value; `mlxreg_io_attr_store()` parses a numeric input, updates the described field, and writes the backing register.
- `mlxreg_io_attr_init()` creates one sysfs sensor attribute per `mlxreg_core_data` entry, using each entry's `label` and `mode`.

## Control Flow
- Probe allocates private state, reads platform data, obtains the regmap value byte width, builds all attributes, registers an hwmon device named `mlxreg_io`, initializes the mutex, and stores driver data.
- Reads lock the mutex, call `mlxreg_io_get_reg()` in read mode, unlock, and emit an unsigned integer.
- Writes reject oversized input, parse `u32`, lock the mutex, call `mlxreg_io_get_reg()` in write mode to merge the new field with the existing register value, write the result with `regmap_write()`, and unlock.
- Remove destroys the mutex; devm-managed hwmon and attribute memory are released by the driver core.

## Dependencies
- Uses hwmon, sensor sysfs helpers, regmap, platform devices, and platform data from `<linux/platform_data/mlxreg.h>`.
- Depends on parent drivers to provide a valid regmap and correct `mlxreg_core_data` field descriptions.

## Integration Points
- Instantiated by platform drivers such as `mlxreg-dpu.c`, `mlxreg-lc.c`, and `nvsw-sn2201.c`.
- Provides the user-facing register-control surface for board management CPLDs/FPGAs.
- Shares the parent regmap with LED, watchdog, hotplug, and other platform children.

## Risks
- Field semantics depend on `mask`, `bit`, and `regnum` conventions; incorrect platform data can expose inverted values or write unintended bits.
- Full-register and multi-register behavior is inferred from `bit == 0`, `mask == 0`, and `regnum`; new data definitions must match those conventions.
- Multi-register reads are read-only in practice but the generic store path does not explicitly reject `regnum > 1`; platform data should avoid writable multi-register entries.
- Attribute count is bounded by static arrays sized for 96 entries; larger platform data would overflow if not checked elsewhere.

## Test and Build Signals
- Build requires hwmon and regmap support.
- Probe success creates an `mlxreg_io` hwmon device with labels matching platform data.
- Runtime tests should verify single-bit, bit-field, full-register, and multi-register reads, plus writable field updates that preserve unrelated bits.
- Error paths should be checked with invalid input length, parse failures, and regmap read/write failures.
