# Research: sources/linux/drivers/platform/x86/lenovo/wmi-gamezone.c

## Purpose
This driver exposes Lenovo GameZone thermal modes as Linux platform profiles for Lenovo Legion gaming devices. It also provides a notifier service allowing other Lenovo WMI code to query the current thermal mode.

## Important APIs/Data Structures
`struct lwmi_gz_priv` stores current mode, WMI device, platform-profile device, notifier blocks, a spinlock, and extreme-mode support. WMI method IDs `43`, `44`, and `45` query support, set SmartFan mode, and get SmartFan mode. `struct platform_profile_ops` implements probe/get/set.

## Control Flow
Probe registers a platform-profile device, initializes the current mode through WMI, subscribes to Lenovo WMI thermal events, and registers a thermal-mode query notifier. Platform-profile probe queries firmware support and enables low-power, balanced, performance, custom, and optionally max-power choices. Profile get/set translate between platform profile enums and Lenovo thermal-mode IDs. Thermal event callbacks update cached mode and notify platform-profile users.

## Dependencies
It depends on WMI method evaluation via `lwmi_dev_evaluate_int()`, platform profile core, DMI quirks, spinlocks, and notifier helpers from `wmi-events.h` and `wmi-helpers.h`.

## Integration Points
`wmi-events.c` sends thermal-mode events consumed here. `wmi-other.c` calls `lwmi_tm_notifier_call()` from the helpers module, which reaches GameZone's mode notifier. DMI entries disable extreme mode on specific Legion Go models with incomplete firmware support.

## Risks
Mode translation must stay aligned with both firmware IDs and platform-profile semantics. The extreme-mode quirk list is firmware/model sensitive. A failed platform-profile registration returns `-ENODEV`, which prevents all downstream current-mode query support.

## Test/Build Signals
Build signals include imports from `LENOVO_WMI_EVENTS` and `LENOVO_WMI_HELPERS`. Runtime tests should verify WMI support-version handling, DMI quirk behavior, profile get/set round trips, event-driven `platform_profile_notify()`, and successful custom-mode queries by `wmi-other`.
