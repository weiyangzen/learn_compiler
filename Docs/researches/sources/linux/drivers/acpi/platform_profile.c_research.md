# Research: sources/linux/drivers/acpi/platform_profile.c

## Purpose
Implements the generic ACPI platform-profile sysfs framework. It aggregates per-driver platform profile handlers into both per-handler class devices and the legacy global `/sys/firmware/acpi/platform_profile*` interface.

## Important APIs/Data Structures
`struct platform_profile_handler` stores the handler name, class device, supported profile bitmaps, hidden-choice bitmap, and `struct platform_profile_ops`. Exported APIs are `platform_profile_notify()`, `platform_profile_cycle()`, `platform_profile_register()`, `platform_profile_remove()`, and `devm_platform_profile_register()`.

## Control Flow
Module init registers the `platform-profile` class and creates the ACPI kobject attribute group. When a driver registers, `platform_profile_register()` runs the driver's `probe()` callback to populate supported choices, optionally collects hidden choices, allocates an IDA minor, registers a class device, and updates the legacy global group. Reads aggregate profile state by iterating all class devices under `profile_lock`; writes validate the requested string against the intersection of supported choices and dispatch `profile_set()` to each handler, then notify both per-device and global sysfs nodes.

## Dependencies
Depends on `linux/platform_profile.h`, sysfs, the device model, IDA allocation, and ACPI's global `acpi_kobj`. Actual hardware semantics come from external driver-supplied `platform_profile_ops`.

## Integration Points
This file is a cross-driver framework rather than hardware support itself. Laptop/platform drivers register with it to gain a consistent user-facing interface; the global ACPI sysfs attributes only become visible when at least one handler exists.

## Risks
Aggregation semantics are intentionally conservative: the legacy interface only exposes the intersection of all handlers' choices, and mixed current states collapse to `custom`. A misbehaving handler can break global reads/writes because class iteration propagates callback errors directly.

## Test/Build Signals
Build signal is module init/exit and exported registration APIs. Runtime verification is the presence of `platform-profile-*` class devices plus `platform_profile` and `platform_profile_choices` under the ACPI sysfs tree, and correct notifications on profile changes.
