# Research: sources/linux/drivers/power/supply/wilco-charger.c

## Purpose
This platform driver exposes charge-control settings provided by the Wilco embedded controller through standard power-supply properties.

## Important APIs and Data Structures
- EC property IDs `PID_CHARGE_MODE`, `PID_CHARGE_LOWER_LIMIT`, and `PID_CHARGE_UPPER_LIMIT` map to charge type and charge thresholds.
- `enum charge_mode` represents EC-specific modes and is translated to/from `POWER_SUPPLY_CHARGE_TYPE_*`.
- `wilco_charge_props` exposes charge type, start threshold, and end threshold.
- `wilco_ps_desc` registers a writable mains-type supply named `wilco-charger`.

## Control Flow
Probe retrieves the parent `wilco_ec_device` and registers the power supply with it as driver data. Get-property maps the requested power-supply property to an EC byte property, reads it, and converts charge mode values to power-supply enums. Set-property validates charge type or threshold ranges and writes the corresponding EC byte property. All declared properties are reported writable.

## Dependencies
The driver depends on Wilco EC platform data helpers (`wilco_ec_get_byte_property()` and `wilco_ec_set_byte_property()`), the platform bus, and the power-supply core.

## Integration Points
It binds as platform device `wilco-charger` and exposes userspace charge policy under `/sys/class/power_supply/wilco-charger`. The ABI is documented externally in power-supply sysfs documents referenced by the file header.

## Risks
`property_is_writeable()` returns true for all properties without switching on `psp`; this matches the current property list but can overstate writability if future read-only properties are added. Unknown EC charge mode values are translated to `-EBADMSG`. Threshold validation enforces independent ranges but does not enforce lower threshold being below end threshold.

## Test and Build Signals
Build requires Wilco EC platform headers and power-supply APIs. Runtime tests should cover all charge mode translations, invalid EC mode reads, valid/invalid threshold writes, and registration under the parent EC device.
