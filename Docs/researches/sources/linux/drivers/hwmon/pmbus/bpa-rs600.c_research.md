# Research: sources/linux/drivers/hwmon/pmbus/bpa-rs600.c

## Purpose
This PMBus driver supports BluTek BPA-RS600 and BPD-RS600 power supplies while correcting several device-specific PMBus quirks.

## Important APIs/Data Structures
- `enum chips` lists the BPA and BPD variants.
- `bpa_rs600_read_byte_data()` masks nonexistent fan 2 bits from `PMBUS_FAN_CONFIG_12`.
- `bpa_rs600_read_vin()` rewrites non-compliant unsigned linear11 VIN encoding into a compliant representation.
- `bpa_rs600_read_pin_max()` corrects a firmware V5.70 invalid max-input-power value.
- `bpa_rs600_info` defines one-page voltage/current/power/temp/fan capabilities and callback overrides.

## Control Flow
Probe checks required SMBus operations, reads `PMBUS_MFR_MODEL`, validates it against the driver ID table, and registers PMBus info. Runtime callbacks reject undocumented limit/fault commands, sanitize VIN and max input power reads, and mask fan configuration bits before the PMBus core interprets them.

## Dependencies
- Uses I2C SMBus byte/word/block operations, PMBus core, OF matching, and linear PMBus formats.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C IDs `bpa-rs600` and `bpd-rs600`; OF compatible is `blutek,bpa-rs600`.
- Presents corrected telemetry to the standard PMBus hwmon layer.

## Risks
- The VIN correction assumes the observed non-compliant encoding pattern; other firmware variants may behave differently.
- The 1640 W to 700 W correction is firmware-specific and hard-coded.
- Unsupported commands are deliberately hidden to prevent misleading sysfs values.

## Test/Build Signals
- Build with `CONFIG_SENSORS_BPA_RS600`.
- Runtime tests should verify model matching for both variants, one-fan exposure, corrected VIN readings, corrected `MFR_PIN_MAX` on affected firmware, and hidden invalid limits.
