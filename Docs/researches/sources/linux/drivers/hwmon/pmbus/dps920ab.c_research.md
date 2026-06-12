# Research: sources/linux/drivers/hwmon/pmbus/dps920ab.c

## Purpose
This PMBus driver supports Delta DPS920AB power supplies, restricts access to confirmed-good PMBus commands, and exposes manufacturer ID/model through debugfs.

## Important APIs/Data Structures
- `struct dps920ab_data` stores copied manufacturer ID and model strings for debugfs.
- `dps920ab_read_word_data()` allows only datasheet-confirmed reads and returns `-ENXIO` for unsupported commands.
- `dps920ab_write_word_data()` allows writes only to `PMBUS_FAN_COMMAND_1`.
- `dps920ab_info` describes one page of voltage, current, power, temperature, fan, and status capabilities.
- Debugfs show functions expose `mfr_id` and `mfr_model`.

## Control Flow
Probe allocates state, validates `PMBUS_MFR_ID` as `DELTA`, validates `PMBUS_MFR_MODEL` beginning with `DPS-920AB`, stores both strings, registers with PMBus, and creates debugfs files if PMBus debugfs is available. Runtime PMBus callbacks enforce the supported command allowlist and fan-command write restriction.

## Dependencies
- Uses I2C SMBus block reads, PMBus core, debugfs, OF matching, and linear PMBus formats.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C ID `dps920ab` and compatible `delta,dps920ab`.
- PMBus core exposes telemetry, while debugfs provides manufacturer strings.

## Risks
- The PSU may advertise unsupported features; the explicit read/write filters are necessary to avoid invalid accesses.
- Model validation checks exact length 11 but prefix `DPS-920AB`, so format assumptions matter.
- Debugfs is optional and should not affect probe success after PMBus registration.

## Test/Build Signals
- Build with `CONFIG_SENSORS_DPS920AB`.
- Runtime validation should confirm manufacturer/model gating, fan command write behavior, hidden unsupported commands, and readable debugfs `mfr_id`/`mfr_model`.
