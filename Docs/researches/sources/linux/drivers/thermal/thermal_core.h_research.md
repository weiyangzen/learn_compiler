# Research: sources/linux/drivers/thermal/thermal_core.h

## Purpose
This header defines the private core data structures, state flags, helper macros, and internal function declarations shared by thermal core implementation files and governors.

## Important APIs and Data Structures
Important structures include `thermal_attr`, `thermal_trip_attrs`, `thermal_trip_desc`, `thermal_governor`, `thermal_zone_device`, and `thermal_instance`. The header defines thermal-zone state flags, default governor selection based on Kconfig, `THERMAL_NO_TARGET`, governor table macros, guard helpers for zone locking, and conversion macros like `to_thermal_zone()` and `to_cooling_device()`.

## Control Flow
The header itself has no runtime control flow, but it defines the contracts used by `thermal_core.c`: trip descriptors are iterated with `for_each_trip_desc`, trips are mapped back to descriptors with `trip_to_trip_desc`, and governors can be declared into the thermal init table with `THERMAL_GOVERNOR_DECLARE()`.

## Dependencies
The header depends on generic device APIs, cleanup guard support, public `linux/thermal.h`, and private thermal netlink, thresholds, and debugfs headers. It also depends on Kconfig selection of the default governor.

## Integration Points
Thermal governors and core helper files use this header to access internal thermal-zone state, trip lists, cooling instances, and update hooks. It is also the internal bridge to sysfs, debugfs, threshold, and cooling-device statistics helpers.

## Risks
Because this header exposes internal structure layout, edits can have wide blast radius across governors, sysfs code, debugfs, and the core. State flag semantics affect PM and registration/removal races. The flexible `trips[]` member and counted-by annotation require allocation sizes in `thermal_core.c` to stay exact.

## Test and Build Signals
Build validation should cover all thermal governors and optional features such as debugfs, thresholds, and statistics. Runtime signals are indirect: successful thermal-zone registration, trip iteration, governor binding, cooling-device binding, debugfs updates, and PM transitions all validate this contract.
