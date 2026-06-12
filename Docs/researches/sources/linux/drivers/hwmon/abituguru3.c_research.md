# Research: sources/linux/drivers/hwmon/abituguru3.c

## Purpose

This file implements the hwmon driver for revision 3 Abit uGuru sensor chips found on newer Abit motherboards. It exposes read-only sensor values, limits, alarm masks, labels, and device name through sysfs. Unlike `abituguru.c`, this revision 3 driver only reads sensors and settings; it does not allow modifying thresholds or fan control.

## Important APIs and Data Structures

`struct abituguru3_sensor_info` describes one logical sensor: label, hardware port, sensor type, multiplier/divisor, and offset. `struct abituguru3_motherboard_info` maps a uGuru3 motherboard ID and optional DMI names to a null-terminated sensor table. The large `abituguru3_motherboards[]` table is therefore the authority for sensor labels, ordering, scaling, and type.

`struct abituguru3_data` stores the hwmon device, update mutex, I/O base, cache validity, pointer to the detected board's sensor table, dynamic sysfs attributes and name storage, six alarm bytes for up to 48 ports, raw values for 48 sensors, and three cached settings bytes per port.

The key hardware constants are the uGuru3 settings, sensors, and misc banks, `ABIT_UGURU3_VALUES_START`, `ABIT_UGURU3_SETTINGS_START`, `ABIT_UGURU3_ALARMS_START`, and the board ID offset. Sensor types are `ABIT_UGURU3_IN_SENSOR`, `ABIT_UGURU3_TEMP_SENSOR`, and `ABIT_UGURU3_FAN_SENSOR`.

## Control Flow

Initialization first tries `abituguru3_dmi_detect()`. A recognized Abit board can proceed directly; an unknown-but-possible board falls back to `abituguru3_detect()`, which checks idle `DATA` and `CMD` port signatures unless `force` is set. The module then registers a platform driver and a platform device using the fixed uGuru3 I/O-port range.

`abituguru3_probe()` allocates state, reads the motherboard ID from the misc bank, performs a full cache update to confirm hardware presence, locates the motherboard ID in `abituguru3_motherboards[]`, and dynamically creates one sysfs set per described sensor. Generated attribute names use separate numbering for voltage, temperature, and fan classes.

Runtime reads call `abituguru3_update_device()`. It refreshes the cache when invalid or older than one second by reading alarm bytes, then value and setting registers for the first 32 in/temp ports and the 16 fan ports. `show_value()` selects either a raw sensor value or a settings byte, applies the per-sensor scale and offset, and converts temperatures to millidegrees Celsius. `show_alarm()` combines the per-port alarm bitmap with optional alarm-type flags. `show_label()` returns the board-table label.

Low-level access is built around `abituguru3_synchronize()`, `abituguru3_read()`, and `abituguru3_read_increment_offset()`. Every command synchronizes with the uGuru3 state machine, waits for non-busy or ready-for-read status, sends read command metadata, and reads bytes from `CMD`.

## Dependencies

The driver depends on Linux platform, hwmon, hwmon-sysfs, DMI, mutex, delay, jiffies, and raw I/O-port APIs. It uses manual `device_create_file()`/`device_remove_file()` registration and `hwmon_device_register()`. Its board-level interpretation depends on DMI strings and on the in-source motherboard table.

## Integration Points

Integration is through a synthetic platform device at `ABIT_UGURU3_BASE`, an hwmon device, and sysfs attributes for each board-table sensor. DMI provides the first detection path; manual I/O-port probing provides fallback. Suspend locks `update_lock` to prevent in-flight I/O, while resume marks data invalid and re-synchronizes on later reads.

## Risks

The driver is only as accurate as the motherboard table. A valid uGuru3 chip with an unknown ID fails probe, and a board with incorrect table scaling or labels will expose misleading data. Forced loading can access legacy I/O ports on non-uGuru hardware. Dynamic sysfs creation depends on buffer-size assumptions and `ABIT_UGURU3_MAX_NO_SENSORS`; board-table growth beyond that limit fails probe.

Because all sysfs attributes are read-only, the hardware damage risk is lower than in the older uGuru driver, but raw port probing still has platform risk. The read protocol depends on empirical timeouts and may fail on slow or unusual hardware.

## Test and Build Signals

Build signals are successful compilation with hwmon, platform, DMI, and I/O-port support. Runtime smoke tests require uGuru3 hardware: successful DMI or manual detection, a `found Abit uGuru3` log with motherboard ID, hwmon registration, populated `*_label` files matching the table, stable one-second cached reads, correct alarm presentation, and suspend/resume behavior that invalidates stale data without deadlocking hardware access.
