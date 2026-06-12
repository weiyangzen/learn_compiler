# Research: sources/linux/drivers/hwmon/pmbus/delta-ahe50dc-fan.c

## Purpose
This PMBus driver supports the Delta AHE-50DC Open19 power shelf fan control module, exposing fan, temperature, and input-voltage telemetry while avoiding known unsafe commands.

## Important APIs/Data Structures
- `AHE50DC_PMBUS_READ_TEMP4` maps a manufacturer-specific fourth temperature register.
- `ahe50dc_fan_write_byte()` blocks `PMBUS_CLEAR_FAULTS` to avoid fan-speed surges and output glitches.
- `ahe50dc_fan_read_word_data()` restricts readable commands and remaps virtual page 1 temperature to the manufacturer-specific register.
- `ahe50dc_fan_info` defines two virtual pages, direct-format coefficients, fan/temp/VIN capabilities, and PMBus callbacks.
- `ahe50dc_fan_data` sets `PMBUS_NO_CAPABILITY`.

## Control Flow
Probe installs PMBus platform data disabling capability probing and registers `ahe50dc_fan_info`. Runtime reads on page 0 allow only a small supported command set; page 1 exposes a virtual extra temperature. Runtime byte writes reject `CLEAR_FAULTS` and let other writes fall back or fail through PMBus core behavior.

## Dependencies
- Uses PMBus core, I2C matching, OF matching, and PMBus platform flags.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C ID `ahe50dc_fan` and compatible `delta,ahe50dc-fan`.
- Uses `PMBUS_PAGE_VIRTUAL` to add a second temperature page.
- Integrates with the standard hwmon PMBus fan and temperature attributes.

## Risks
- Sending `CLEAR_FAULTS` is explicitly unsafe for this device, so the write callback must continue blocking it.
- Unsupported commands can return `0xffff`; the driver hides them to avoid bogus readings.
- CAPABILITY returns misleading data, so `PMBUS_NO_CAPABILITY` is required to avoid bad PEC behavior.

## Test/Build Signals
- Build with `CONFIG_SENSORS_DELTA_AHE50DC_FAN`.
- Runtime checks should verify page 0 fan/temp/VIN attributes, virtual page temperature, blocked `CLEAR_FAULTS`, and no capability-based PEC enablement.
