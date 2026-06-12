# Research: sources/linux/drivers/hwmon/asus-ec-sensors.c

## Purpose
This driver exposes hardware monitoring data from selected ASUS motherboards whose sensors are reachable through embedded controller registers. It maps DMI board names to a board-specific sensor bitmap, chooses the matching sensor address table for that chipset family, reads EC registers in bank order, and registers a dynamic hwmon device named `asusec`.

## Important APIs and Data Structures
The main data model is `struct ec_board_info`, which carries the supported sensor bitmap, an ACPI mutex path or global-lock marker, and the `enum board_family`. `struct ec_sensor_info` describes one sensor label, hwmon type, and packed bank/index/size address. Runtime state lives in `struct ec_sensors_data`, including selected board info, resolved sensor list, EC register list, bank list, read buffer, cache timestamp, and lock callbacks.

Key APIs are `dmi_first_match()`, `platform_create_bundle()`, `devm_hwmon_device_register_with_info()`, `ec_read()`, `ec_write()`, `acpi_acquire_mutex()`, and `acpi_acquire_global_lock()`. The hwmon callbacks are `asus_ec_hwmon_read()`, `asus_ec_hwmon_read_string()`, and `asus_ec_hwmon_is_visible()`.

## Control Flow
Module init creates a bundled platform device/driver and calls `asus_ec_probe()`. Probe finds the DMI board entry, selects the sensor table for the board family, allocates runtime sensor/register buffers, sets up the ACPI lock strategy, builds sorted bank/register read metadata, creates dynamic `hwmon_channel_info` entries, and registers the hwmon device.

Reads resolve `(type, channel)` to an EC sensor index, refresh the cache at most once per second, acquire the configured ACPI mutex/global lock, switch EC banks through register `0xff`, read all required registers, restore the previous bank, decode signed temperatures and unsigned fan/current/voltage data, and scale temperature/current values to milli-units.

## Dependencies
The driver depends on ACPI EC access, DMI board identification, ASUS firmware mutex/global-lock behavior, kernel hwmon registration, `linux/unaligned.h`, `sort()`, and unit helpers. The supported board matrix is entirely local to this file through DMI entries and family sensor tables.

## Integration Points
It integrates with Linux hwmon as read-only temperature, voltage, current, fan, and label channels. It coordinates with firmware through ACPI locks to reduce EC races. It exposes a `mutex_path` module parameter for overriding the lock path. It is complementary to Super I/O drivers on some boards, as the board table comments note additional sensors may live elsewhere.

## Risks
The EC bank-switching path warns if another actor left the EC in a nonzero bank, so firmware/userspace concurrency is an explicit risk. Wrong board tables or sensor family selection can decode unrelated EC registers. The lock path override can make access unsafe if it points at the wrong mutex.

The local source also contains an apparent duplicated function header for `get_board_info()`, which would be a compile-time syntax issue in this snapshot.

## Test/Build Signals
Build coverage should include DMI table compilation, dynamic hwmon channel creation, and ACPI EC symbols. Runtime validation requires a supported ASUS board because no generic detection exists. Useful signals are successful `asusec` hwmon registration, stable one-second cache refreshes, correct labels, no EC bank race warnings, and clean module unload through the bundled platform device.
