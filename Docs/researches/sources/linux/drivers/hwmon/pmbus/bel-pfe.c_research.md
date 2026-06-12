# Research: sources/linux/drivers/hwmon/pmbus/bel-pfe.c

## Purpose
This PMBus driver supports BEL PFE1100 and PFE3000 power supplies with static PMBus capability descriptions and a status-check workaround.

## Important APIs/Data Structures
- `enum chips` identifies `pfe1100` and `pfe3000`.
- `pfe_plat_data` sets `PMBUS_SKIP_STATUS_CHECK` to avoid false communication-error handling around `VOUT_MODE`.
- `pfe_driver_info[]` describes one-page PFE1100 and seven-page PFE3000 capabilities.
- `pfe_pmbus_probe()` selects the model from match data, applies platform data, resets PFE3000 to page 0, and calls `pmbus_do_probe()`.

## Control Flow
The I2C ID selects the model index. Probe installs PMBus platform flags, writes `PMBUS_PAGE = 0` for PFE3000 to avoid probe failures from unexpected current page state, and registers the selected PMBus info with the core.

## Dependencies
- Uses PMBus core, I2C driver matching, and PMBus platform data.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C names `pfe1100` and `pfe3000`.
- Exposes PFE3000 multi-page rails including main output, standby, share/sense/cathode pages, and PFE1100 one-page PSU telemetry.
- The status-check skip flag changes PMBus core probing behavior for these devices.

## Risks
- No manufacturer/model verification is performed beyond the I2C device ID.
- Skipping PMBus status checks avoids a known quirk but can hide real status-read issues during probe.
- PFE3000 page reset changes device page state but is needed for reliable probing.

## Test/Build Signals
- Build with `CONFIG_SENSORS_BEL_PFE`.
- Runtime validation should check both I2C IDs, PFE3000 multi-page attribute exposure, page-zero setup, and correct behavior despite VOUT_MODE communication-error status.
