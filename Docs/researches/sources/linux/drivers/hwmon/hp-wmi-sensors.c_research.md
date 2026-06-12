# Research: sources/linux/drivers/hwmon/hp-wmi-sensors.c

## Purpose

This WMI hwmon driver exposes numeric sensor data from HP business-class systems. It parses HP BIOS WMI objects, classifies connected temperature, voltage, current, fan, and intrusion sensors, maps them into hwmon channels, and optionally handles WMI sensor events for alarm attributes.

## Important APIs/Data Structures

- `struct hp_wmi_numeric_sensor` mirrors HPBIOS_BIOSNumericSensor properties, including strings, status, states, units, modifier, and current reading.
- `struct hp_wmi_info` wraps a numeric sensor with WMI instance number, hwmon type, cached scaled value, alarm flags, and update timestamp.
- `struct hp_wmi_sensors` is global driver state: WMI device, per-type `info_map`, channel counts, intrusion state, and mutex.
- Property maps and enums validate ACPI package layouts for numeric sensors, platform events, and event payloads.
- `hp_wmi_chip_info` is filled dynamically after channel discovery.

## Control Flow

- `hp_wmi_sensors_probe()` allocates state, initializes the lock, stores driver data, and calls `hp_wmi_sensors_init()`.
- Initialization reads platform-event instances, reads numeric-sensor instances, validates old/new WMI object variants, filters disconnected and unsupported sensors, scales initial readings, and builds per-type channel maps.
- Event discovery matches freeform HP event names/descriptions to fan, temperature, and intrusion channels. If usable events exist, the driver installs a WMI notify handler and adds alarm/intrusion config bits.
- hwmon reads update a sensor at most once per second through `wmidev_block_query()`, refresh fungible fields, scale units, and return input/fault/alarm values.
- WMI notify events validate the event package, classify the event, set matching alarm flags, or latch intrusion state.

## Dependencies

- ACPI/WMI APIs for block queries, instance counts, and notify handlers.
- hwmon generated attributes, thermal-zone registration via `HWMON_C_REGISTER_TZ`, debugfs, jiffies, mutexes, UTF-16 to UTF-8 conversion, and unit conversion helpers.
- The driver is bound by WMI GUID `8F1F6435-9F42-42C8-BADC-0E9424F20C9A`.

## Integration Points

- hwmon device name is `hp_wmi_sensors`.
- Temperature channels include input, label, fault, and optionally alarm; fan channels include input, label, fault, and optionally alarm; voltage/current channels expose input and label; intrusion exposes an alarm that userspace can clear by writing zero.
- Debugfs tree `hp-wmi-sensors-<id>` exposes raw parsed sensor and platform-event properties when debugfs is enabled.
- Event handler uses GUID `95F24279-4D7B-4334-9387-ACCDC67EF61C` and platform-events GUID `41227C2D-80E1-423F-8B8E-87E32755A0EB`.

## Risks

- HP WMI object layouts vary; the driver supports old and new numeric-sensor variants with index-offset logic that is sensitive to package shape.
- Sensor and event matching depends on freeform strings, so unknown BIOS wording can omit alarm support even when events exist.
- `hp_wmi_chip_info` is static but its `.info` pointer is assigned dynamically during init; multiple devices would share that field.
- Alarm reads clear per-sensor alarm flags, while fault reads poll current operational status; userspace must distinguish latched events from current faults.
- Failed event-handler installation intentionally degrades alarm support while leaving ordinary sensors available.

## Test/Build Signals

- Build should resolve WMI, ACPI, debugfs, NLS UTF conversion, hwmon, and unit helpers.
- Probe tests should cover missing numeric-sensor instances, disconnected sensors, unsupported units, old/new object layouts, and debugfs-only operation with no connected sensors.
- Runtime tests should verify scaling for Celsius, Fahrenheit, Kelvin, volts, amps, RPM, unit modifiers, and `LONG_MAX` saturation.
- Event tests should inject fan stall, thermal critical, intrusion, malformed package, and unmatched event strings to confirm alarms and degradation behavior.
