# Research: sources/linux/drivers/acpi/thermal.c

## Purpose
Implements the ACPI thermal-zone driver. It evaluates ACPI thermal methods, registers Linux thermal zones and trips, binds cooling devices through ACPI handle lists, handles thermal notifications, and applies platform/user quirks for broken firmware.

## Important APIs/data structures
- Core state:
  - `struct acpi_thermal`
  - nested trip structures `struct acpi_thermal_trip`, `struct acpi_thermal_passive`, `struct acpi_thermal_active`, `struct acpi_thermal_trips`
- Thermal acquisition helpers:
  - `acpi_thermal_get_temperature()`
  - `acpi_thermal_get_polling_frequency()`
  - `acpi_thermal_get_critical_trip()`
  - `acpi_thermal_get_hot_trip()`
  - `acpi_thermal_get_trip_points()`
- Update/notification helpers:
  - `acpi_thermal_notify()`
  - `acpi_thermal_trips_update()`
  - `acpi_queue_thermal_check()`
  - `acpi_thermal_check_fn()`
- Registration:
  - `acpi_thermal_probe()`
  - `acpi_thermal_register_thermal_zone()`
  - `acpi_thermal_remove()`
- Linux thermal ops:
  - `acpi_thermal_zone_ops`
- Tuning knobs:
  - module params `act`, `crt`, `tzp`, `off`, `psv`
  - DMI quirk callbacks `thermal_act()`, `thermal_nocrt()`, `thermal_tzp()`, `thermal_psv()`

## Control flow
- Probe path:
  - `acpi_thermal_probe()` fetches the ACPI companion, allocates `struct acpi_thermal`, applies AML dependency workaround ordering, forces `_SCP` to active cooling mode, reads passive/active trips plus critical/hot trips, reads current temperature and polling frequency, guesses the Kelvin offset convention, builds a `thermal_trip` table, registers the thermal zone, initializes async work state, and installs ACPI notify handling.
- Trip handling:
  - Passive and active trips are stored as ACPI deci-Kelvin thresholds with associated handle lists from `_PSL`/`_ALx`.
  - `acpi_thermal_adjust_trip()` updates trip temperatures or device lists on threshold/device notifications, then pushes new values into the thermal core.
  - Critical/hot trips are mapped to thermal-core trip entries without attached ACPI handle lists.
- Temperature monitoring:
  - `thermal_get_temp()` re-evaluates `_TMP`.
  - `thermal_get_trend()` uses ACPI passive policy coefficients (`_TC1`, `_TC2`, delay) for passive trend reporting and simple threshold comparison for active trips.
  - `acpi_thermal_check_fn()` coalesces queued work with a refcount/mutex scheme and calls `thermal_zone_device_update()`.
- Notifications:
  - ACPI event `0x80` queues a temperature check.
  - `0x81` and `0x82` refresh trip thresholds or device bindings and send ACPI netlink events.
- Remove/suspend:
  - Remove flushes work, unregisters notify handlers and thermal zone state, and frees handle lists.
  - PM prepare flushes queued checks; PM complete requeues a post-resume check.

## Dependencies
- ACPI helpers from this directory:
  - temperature/trip readers from `thermal_lib.c`
  - handle-list helpers from `utils.c`
- Linux thermal framework registration/binding APIs and tripless/tripful zone registration.
- Platform-device / ACPI scan integration through the ACPI thermal HID and `platform_driver`.
- Workqueue infrastructure with a dedicated high-priority reclaim-capable per-CPU workqueue.

## Integration points
- Consumes `struct acpi_device` objects created by `scan.c`.
- Produces Linux thermal zones named `acpitz`, with sysfs links both from the ACPI device to the thermal zone and back.
- Uses ACPI handle lists to decide which thermal cooling devices should bind to which active/passive trips.
- Emits ACPI netlink thermal events for userspace observers.

## Risks
- Firmware dependencies are substantial; the explicit AML ordering workaround exists because evaluating `_TMP` and trip methods in the wrong order can cause bad data or even power-off on some systems.
- Trip/device changes at runtime are treated as firmware exceptions worth reporting, suggesting uncommon but brittle behavior.
- Temperature conversion uses a heuristic 273.1/273.2 K offset guess, which improves display quality but is still inference.
- User/module overrides (`act`, `crt`, `psv`, `tzp`, `off`) can significantly alter thermal policy and may hide firmware issues.

## Test/build signals
- Build signals:
  - registered as platform driver `acpi-thermal` with ACPI HID match `ACPI_THERMAL_HID`.
  - imports namespace `ACPI_THERMAL`.
- Runtime signals:
  - logs zone registration, initial temperature, firmware-bug messages for invalid critical trips or missing valid trip points, and DMI quirk activation notices.
  - failure to read `_TMP` aborts probe.
