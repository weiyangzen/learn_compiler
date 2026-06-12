# Research: sources/linux/drivers/platform/x86/toshiba_haps.c

## Purpose

`toshiba_haps.c` implements the Toshiba HDD Active Protection Sensor driver for ACPI HID `TOS620A`. It exposes sysfs controls for HDD shock-protection sensitivity and reset, sends ACPI netlink events for firmware notifications, and manages protection state across suspend and resume.

## Important APIs/Data Structures

- `struct toshiba_haps_dev` stores the ACPI device and current `protection_level`.
- `toshiba_haps_available` checks `_STA` to avoid binding when the HDD protection device is absent or an SSD-only configuration causes firmware to report unavailable.
- `toshiba_haps_protection_level` executes `PTLV` with levels `0` through `3`, where `0` disables protection and `1`-`3` select low/medium/high sensitivity.
- `toshiba_haps_reset_protection` evaluates `RSSS`.
- Sysfs attributes are `protection_level` (read/write) and `reset_protection` (write-only, accepts only `1`).
- `toshiba_haps` is a global singleton guard.

## Control Flow

Probe refuses a second active device with `-EBUSY`, checks availability, allocates state with default protection level `2`, stores it in both ACPI and platform device data, writes level `2` to firmware, creates the sysfs group on the ACPI device, installs an ACPI notify handler, and publishes the singleton pointer.

Sysfs writes validate numeric input before calling firmware. Protection level writes accept only `0..3`; reset writes accept only `1`. Notifications log the event and call `acpi_bus_generate_netlink_event` with the ACPI device class and name. Remove unregisters the notify handler, removes sysfs files, clears global and device data, and relies on devm allocation for memory.

During suspend, the driver disables protection by setting level `0`. During resume, it restores the cached protection level and then resets the protection interface.

## Dependencies

The driver depends on ACPI platform matching, ACPI method evaluation, sysfs attribute groups, platform devices, and PM sleep hooks. Firmware must provide `_STA`, `PTLV`, and `RSSS` for full operation.

## Integration Points

- ACPI match table binds to `TOS620A`.
- Sysfs files are attached to the ACPI device kobject.
- ACPI notifications are surfaced through kernel ACPI netlink events.
- PM hooks preserve user-selected protection level across suspend/resume.

## Risks

- The resume path overwrites `ret` after restoring the protection level, so an error from the restore call can be lost if reset succeeds.
- The global `toshiba_haps` singleton prevents multiple devices, which matches likely hardware but is still an explicit limitation.
- Availability treats `_STA` evaluation failure as not available and returns `0`, which suppresses probe rather than surfacing a hard error.
- `protection_level_show` uses cached state rather than reading firmware back.

## Test/Build Signals

Build coverage requires ACPI, platform device, sysfs, and PM support. Runtime signals include binding to `TOS620A`, `_STA` presence, successful initial `PTLV(2)`, creation of `protection_level` and `reset_protection`, ACPI netlink notifications on device events, suspend `PTLV(0)`, and resume restoration plus `RSSS`.
