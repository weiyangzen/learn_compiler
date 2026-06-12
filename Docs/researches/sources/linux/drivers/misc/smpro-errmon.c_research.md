# Research: sources/linux/drivers/misc/smpro-errmon.c

## Purpose
`smpro-errmon.c` exposes Ampere Altra SMpro error monitoring registers through sysfs. It reports core, memory, PCIe, miscellaneous CE/UE records, internal SMpro/PMpro errors and warnings, environmental event data, and DIMM syndrome values.

## Important APIs/Data Structures
`struct smpro_errmon` stores the parent regmap. `struct smpro_error_hdr` maps each 48-byte error class to count, length, data, and maximum-count registers. `struct smpro_int_error_hdr` maps SMpro/PMpro internal status/info/data/warn registers. Macros generate many read-only `DEVICE_ATTR_RO()` sysfs attributes, collected in `smpro_errmon_groups`.

## Control Flow
Probe allocates driver data and obtains the parent regmap. Sysfs reads dispatch into helper functions: overflow attributes read bit 8 of the count register; error attributes read count, length, and a no-increment data block, then clear the error by writing `0x100`; internal error/warn attributes first check `GPI_RAS_ERR`, read low/high fields, clear the specific type bit, and format raw bytes; event attributes read and clear event data; DIMM syndrome attributes check boot stage, select a slot, read syndrome data, and emit hex.

## Dependencies
The driver depends on a parent device that provides a regmap, platform-device binding under the name `smpro-errmon`, sysfs device groups, and regmap single/no-increment accessors. It uses only local register definitions for the SMpro BMC interface.

## Integration Points
This is an MFD-style child driver: `dev_get_regmap(pdev->dev.parent, NULL)` is the only hardware access channel. Its sysfs files become the user-visible ABI for error monitoring. Reads have side effects for many attributes because they clear firmware-latched error or event registers.

## Risks
Several read paths return `0` when no data is present, yielding an empty sysfs read rather than a formatted zero. Error record clearing happens after read, so failed user reads or repeated reads can affect diagnostics. `smpro_error_data_read()` masks `err_count` before checking `ret`, so a failed regmap read can still modify an uninitialized local value before returning. DIMM syndrome access depends on boot stage matching `DIMM_SYNDROME_STAGE`.

## Test/Build Signals
Build needs platform, regmap, and module support. Runtime validation should check that probe finds the parent regmap, all expected sysfs attributes appear, empty/no-error reads behave as expected, injected or firmware-reported error records return 48-byte hex data and clear after read, and event/DIMM syndrome attributes match hardware state.
