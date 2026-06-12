# Research: sources/linux/drivers/hwmon/pmbus/hac300s.c

## Purpose
This PMBus driver supports Hi-Tron HAC300S power supplies and compensates for VOUT values encoded as linear11 despite missing `PMBUS_VOUT_MODE` support.

## Important APIs/Data Structures
- `struct hac300s_data` embeds `pmbus_driver_info` and stores the detected VOUT exponent.
- `hac300s_read_byte_data()` fakes `PMBUS_VOUT_MODE` using the detected exponent.
- `hac300s_read_word_data()` strips the exponent bits from VOUT-related linear11 words before PMBus core scaling.
- `hac300s_info` advertises temperature, VOUT, IOUT, POUT, and status capabilities.
- `hac300s_pdata` sets `PMBUS_NO_CAPABILITY`.

## Control Flow
Probe validates required SMBus operations, reads `PMBUS_READ_VOUT`, extracts the linear11 exponent, copies the static info into per-device state, installs platform data disabling capability probing, and registers with PMBus. Runtime callbacks synthesize VOUT mode and sanitize VOUT-related reads.

## Dependencies
- Uses I2C SMBus byte/word operations, PMBus core, bitfield helpers, OF matching, and PMBus platform flags.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C ID `hac300s` and compatible `hitron,hac300s`.
- Presents corrected VOUT values to the common PMBus hwmon layer.

## Risks
- The driver derives one exponent from initial `READ_VOUT`; if hardware changes encoding dynamically, values would be misinterpreted.
- Only VOUT-related registers are sanitized; other non-standard encodings would need additional callbacks.
- `PMBUS_NO_CAPABILITY` is required because the device does not support normal capability discovery.

## Test/Build Signals
- Build with `CONFIG_SENSORS_HAC300S`.
- Runtime validation should verify exponent extraction, synthetic `VOUT_MODE`, correct VOUT scaling, and absence of capability-probe failures.
