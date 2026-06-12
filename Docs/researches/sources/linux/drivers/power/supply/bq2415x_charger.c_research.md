# Research: sources/linux/drivers/power/supply/bq2415x_charger.c

## Purpose

This file implements the Linux power-supply driver for TI bq2415x single-cell USB charger chips, including bq24150, bq24150a, bq24151, bq24151a, bq24152, bq24153, bq24153a, bq24155, bq24156, bq24156a, bq24157s, and bq24158 variants. It registers one USB-type power supply, exposes basic status/model/online properties, and adds a large sysfs control surface for chip-specific settings such as current limit, weak battery voltage, regulation voltage, charge current, termination current, timer state, mode, and raw registers.

The driver also owns the chip safety timer reset loop. It periodically kicks the charger timer, watches for fault status, and can enter an automatic mode where another power supply reports available USB current and this driver maps that current into bq2415x charger modes.

## Important APIs/Data Structures

- `struct bq2415x_device` is the central state object. It stores the Linux device, platform/init data, registered `power_supply`, dynamic names/model strings, delayed timer work, notifier state, detected/requested charger modes, chip ID, timer error text, automode/autotimer flags, cached charge status, and a unique ID allocated from `bq2415x_id`.
- `enum bq2415x_command` abstracts register operations such as timer reset, status queries, charger enable/disable, boost mode, high impedance, OTG pin handling, part number, revision, and vendor code.
- `enum bq2415x_chip` and `bq2415x_chip_name[]` map compatible/I2C/ACPI identities to model strings and detection results.
- `bq2415x_i2c_read()`, `bq2415x_i2c_write()`, `bq2415x_i2c_read_mask()`, `bq2415x_i2c_write_mask()`, and bit helpers are the low-level register access layer. They use explicit I2C transfers guarded by the global `bq2415x_i2c_mutex`.
- `bq2415x_exec_command()` is the main command dispatcher, translating `enum bq2415x_command` into masked reads/writes against the five charger registers.
- Setter/getter pairs such as `bq2415x_set_current_limit()`, `bq2415x_set_battery_regulation_voltage()`, `bq2415x_set_charge_current()`, and `bq2415x_set_termination_current()` encode user-visible milliamp/millivolt values into chip register fields.
- `bq2415x_power_supply_props` includes `STATUS`, `MODEL_NAME`, and `ONLINE`.
- The sysfs attribute group `bq2415x_sysfs_groups` exposes the chip-specific controls that are not modeled as generic power-supply properties.

## Control Flow

Probe starts in `bq2415x_probe()`. It requires device tree, platform data, or ACPI, allocates a unique ID via `idr_alloc()`, creates a name, allocates `struct bq2415x_device`, reads firmware/platform configuration, resets the chip, registers the power supply through `bq2415x_power_supply_init()`, and programs defaults through `bq2415x_set_defaults()`.

`bq2415x_power_supply_init()` detects the chip and revision, builds a descriptive `MODEL_NAME`, and registers the charger with sysfs attribute groups attached. After registration, probe optionally registers a power-supply notifier when `ti,usb-charger-detection` or platform `notify_device` is provided. Initial `CURRENT_MAX` from that supplier is converted by `bq2415x_update_reported_mode()` and may immediately drive `bq2415x_set_mode()`.

`bq2415x_timer_work()` is the recurring runtime path. It applies automode changes, detects charge-status changes, resets the hardware timer, reads boost/fault state, maps fault codes to logged errors, and disables charging/automode for fatal conditions. The timer is started by `bq2415x_set_autotimer(bq, 1)` during probe and stopped during power-supply exit/remove.

Remove unregisters the notifier, drops the phandle reference, unregisters the power supply, resets the chip, removes the IDR allocation, and frees the dynamic device name.

## Dependencies

- Linux I2C core for raw transfer-based register access.
- Linux power-supply core for charger registration, notifier events, properties, and `power_supply_changed()`.
- `linux/power/bq2415x_charger.h` for platform data and charger mode definitions.
- OF/ACPI/property APIs for firmware configuration.
- Workqueues and delayed work for timer maintenance.
- IDR and global mutexes for per-device ID allocation, timer coordination, and serialized I2C access.
- Sysfs APIs through power-supply attribute groups.

## Integration Points

- Device binding is via I2C IDs, ACPI IDs, and OF compatibles for all supported bq2415x variants. The I2C driver name is `bq2415x-charger`.
- Firmware/platform properties include `ti,current-limit`, `ti,weak-battery-voltage`, `ti,battery-regulation-voltage`, `ti,charge-current`, `ti,termination-current`, `ti,resistor-sense`, and optional `ti,usb-charger-detection`.
- The optional notifier integrates with an upstream USB charger-detection power supply by reading its `POWER_SUPPLY_PROP_CURRENT_MAX`.
- Userspace sees `/sys/class/power_supply/<name>/` power-supply properties plus bq2415x-specific sysfs attributes including `mode`, `reported_mode`, `timer`, `registers`, `current_limit`, and enable/status controls.

## Risks

- The driver has a large nonstandard sysfs ABI, so changes to naming or value encoding would be user-visible.
- It uses global mutexes for I2C and timer operations across all instances; this simplifies serialization but can couple independent devices.
- Timer reset failure or fatal fault status forces mode off and disables automode, so transient I2C errors can have visible charging impact.
- Automode depends on an external power-supply notifier and `CURRENT_MAX`; wrong supplier matching or missing notification can leave the charger in a conservative mode.
- Several register value conversions use coarse discrete tables or formulas; boundary changes can alter current/voltage limits.
- Remove resets the chip, so unload behavior intentionally returns hardware to defaults and may interrupt charging.

## Test/Build Signals

- Build coverage should include `CONFIG_I2C`, `CONFIG_POWER_SUPPLY`, OF and ACPI variants, and the header `linux/power/bq2415x_charger.h`.
- Probe tests need successful property parsing for all required firmware properties and correct failure behavior when no OF/platform/ACPI data is present.
- Runtime tests should exercise power-supply `STATUS`/`ONLINE`, sysfs setters/getters, timer enable/disable, notifier-driven automode, fatal fault handling, and remove cleanup.
- Hardware or emulated I2C tests should verify register encodings for current limit, charge current, termination current, voltage regulation, weak battery voltage, boost, and charger enable.
