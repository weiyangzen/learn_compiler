# Research: sources/linux/drivers/hwmon/pmbus/crps.c

## Purpose
This PMBus driver supports Intel Common Redundant Power Supply devices matching model `03NK260`.

## Important APIs/Data Structures
- `crps_info` describes one PMBus page with input/output voltage/current/power, temperatures, fan, and associated status capabilities.
- `crps_probe()` reads and validates `PMBUS_MFR_MODEL` before registering PMBus.
- I2C ID `intel_crps185` and OF compatible `intel,crps185` identify the device.

## Control Flow
Probe reads the manufacturer model block, rejects anything that is not exactly seven bytes matching `03NK260`, calls `pmbus_do_probe()`, and reports errors through `dev_err_probe()`.

## Dependencies
- Uses I2C SMBus block reads, PMBus core, OF matching, and module I2C registration.
- Imports the `PMBUS` namespace.

## Integration Points
- Exposes standard PMBus hwmon telemetry for the supported CRPS model.
- Build integration is through `CONFIG_SENSORS_CRPS`.

## Risks
- The driver is intentionally narrow and rejects other Intel CRPS variants unless their model string matches.
- It relies on default PMBus linear data format and provides no device-specific read/write callbacks.
- The Makefile contains a duplicate `crps.o` entry, which should be watched in build maintenance.

## Test/Build Signals
- Build with `CONFIG_SENSORS_CRPS`.
- Runtime validation should verify model rejection/acceptance, standard PMBus attributes, and successful probe through both I2C ID and OF compatible paths.
