# Research: sources/linux/drivers/acpi/dptf/dptf_power.c

## Purpose
Implements the Intel DPTF platform power participant driver, exposing power-telemetry and battery-related participant data through sysfs and updating userspace when firmware signals changes.

## Important APIs/Data Structures
- `DPTF_POWER_SHOW(...)`: macro-generated read-only sysfs accessors for ACPI integer methods such as `PMAX`, `PSRC`, `ARTG`, `PBSS`, `CTYP`, `PROP`, `RBHF`, `VBNL`, and `CMPP`.
- `prochot_confirm_store()`: writable sysfs hook that calls firmware method `PBOK` with a user-supplied sequence number.
- Attribute groups: `dptf_power_attribute_group` and `dptf_battery_attribute_group`.
- Participant typing helper: `dptf_participant_type()` reads ACPI `PTYP`.
- Event handler: `dptf_power_notify()` maps ACPI notify codes to changed sysfs attributes and calls `sysfs_notify()`.
- Driver lifecycle: `dptf_power_add()`, `dptf_power_remove()`, `int3407_device_ids[]`.

## Control Flow
Probe starts in `dptf_power_add()`, which resolves the ACPI companion and reads `PTYP`. Participant type `0x11` selects the general power attribute group, while `0x0C` selects the battery-oriented group; other participant types are rejected. The driver then installs an ACPI device notify handler, creates the chosen sysfs group, and stores the ACPI device as driver data.

Reads are simple firmware passthroughs: each sysfs show callback evaluates one ACPI integer object and prints it. Notifications enter `dptf_power_notify()`, which decodes the ACPI event code into one sysfs attribute name and uses `sysfs_notify()` on either the `dptf_power` or `dptf_battery` group based on the participant type so userspace knows which value to reread.

Removal tears down the notify handler and removes whichever sysfs group was installed.

## Dependencies
- ACPI method evaluation and notify-handler infrastructure.
- Platform-driver core and sysfs attribute groups.
- Firmware-defined participant typing (`PTYP`) and DPTF method/event names.

## Integration Points
- Binds as `dptf_power` to `INT3407`, `INT3532`, and multiple `INTC10xx` participant IDs.
- Exposes DPTF telemetry entirely via sysfs, leaving policy decisions to userspace or other DPTF components.
- Uses `sysfs_notify()` to integrate ACPI firmware change notifications with userspace polling/event loops.

## Risks
- The participant-type switch is narrow; unsupported or changed firmware `PTYP` values make otherwise matching IDs unusable.
- Sysfs values are direct firmware integers with little semantic validation, so bogus firmware readings propagate straight to userspace.
- The event-to-attribute mapping is hard-coded and partial; unsupported notify codes are logged and ignored.
- The attribute name `current_discharge_capbility_ma` carries the source typo into the ABI, so it is effectively frozen.

## Test/Build Signals
- Built when `CONFIG_DPTF_POWER` is enabled.
- Successful probe is visible through either a `dptf_power` or `dptf_battery` sysfs group on the platform device.
- Runtime notification behavior can be checked by watching `sysfs_notify()`-driven rereads after ACPI events such as `MAX_POWER_CHANGED` or `POWER_STATE_CHANGED`.
