# Research: sources/linux/drivers/scsi/raid_class.c

## Purpose

This file implements a generic RAID visualization transport class. It lets RAID-capable lower-level drivers expose RAID level, resync progress, state, and component devices through a common class interface, initially matching SCSI devices whose host template cookie belongs to the registering RAID function template.

## Important APIs/Data Structures

- `struct raid_internal`: wraps public `struct raid_template`, the provider's `raid_function_template`, and sysfs attribute arrays.
- `struct raid_component`: represents a registered component device with list linkage, `struct device`, and component number.
- `raid_match()`: attribute-container match callback for SCSI devices that belong to the registering host template and satisfy `is_raid()`.
- `raid_setup()` and `raid_remove()`: allocate/free per-class-device `struct raid_data`, initialize component list, and unregister component devices on removal.
- `raid_state_name()` and `raid_level_name()`: convert enum values to sysfs strings.
- Attribute macros generate read-only `level`, `resync`, and `state` sysfs show methods.
- `raid_class_attach()` and `raid_class_release()`: exported attach/release API for RAID providers.

## Control Flow

Module initialization registers `raid_class` as a transport class. A lower-level RAID provider calls `raid_class_attach()`, which allocates `raid_internal`, records callbacks, configures the attribute container, registers it, and publishes the three attributes.

When devices appear, `raid_match()` checks whether a device is a SCSI device, whether the provider cookie matches the SCSI host template, and whether provider `is_raid()` accepts it. For matched class devices, `raid_setup()` allocates `raid_data`. Attribute reads optionally invoke provider refresh callbacks such as `get_resync()` or `get_state()` before formatting cached `raid_data` fields. Removal unregisters components and frees `raid_data`.

## Dependencies

The file depends on the Linux transport class and attribute-container infrastructure, device model, list management, allocation helpers, `linux/raid_class.h`, and SCSI device/host helpers for the current matching implementation.

## Integration Points

- RAID providers attach via `raid_class_attach()` with a `raid_function_template`.
- SCSI hosts are matched through `sdev->host->hostt` compared with provider `cookie`.
- Sysfs exposes `level`, `resync`, and `state` through transport-class attributes.
- Component devices are managed through `device_unregister()` during RAID device removal.

## Risks

- Matching currently only covers SCSI devices; the file explicitly leaves other subsystems as a FIXME.
- `raid_remove()` prints error-level diagnostic messages for normal removal, which can be noisy.
- Provider callbacks update `raid_data` indirectly using `dev->parent`; incorrect provider assumptions can expose stale or wrong attributes.
- `raid_state_name()` and `raid_level_name()` can return `NULL` for unrecognized enum values, which would make `%s` formatting unsafe.
- Component lifetime depends on provider-created components being linked on `component_list` and safe for `device_unregister()` during removal.

## Test/Build Signals

- Build signals include successful registration against `linux/raid_class.h` and transport class APIs.
- Runtime signals include `/sys/class/raid_devices` entries for matching RAID-capable SCSI devices and readable `level`, `resync`, and `state` attributes.
- Removal tests should verify component unregister ordering and absence of use-after-free in `raid_data`.
- Provider integration tests should validate that callbacks populate enum values known to the local name tables.
