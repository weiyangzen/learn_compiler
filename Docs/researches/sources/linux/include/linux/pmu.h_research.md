# Research: sources/linux/include/linux/pmu.h

## Purpose
Declares interfaces for the Apple Power Management Unit microcontroller used on older PowerBook systems for ADB, battery, RTC, backlight, restart, and shutdown control.

## Important APIs/data structures
APIs include `find_via_pmu()`, `pmu_request()`, `pmu_queue_request()`, polling and wait helpers, `pmu_suspend/resume()`, IR LED control, RTC get/set, restart/shutdown/unlock, presence/model queries, and backlight sleep/init. `struct pmu_battery_info` tracks flags, charge, max charge, amperage, voltage, and time remaining. Global state includes battery count, battery array, power flags, and optional hibernation suspend state.

## Control flow
Callers submit ADB requests to the PMU, poll or wait for completion, and use specialized helpers for system power transitions and RTC/battery access. Suspend helpers are real only for `CONFIG_ADB_PMU`.

## Dependencies
The header includes RTC types and UAPI PMU definitions; ADB request types are expected from related PMU/ADB declarations.

## Integration points
PowerPC platform code, ADB, RTC, battery reporting, backlight, hibernation, restart, and shutdown paths use these declarations.

## Risks
`pmu_suspend()` is explicitly not stackable. Several globals expose shared hardware state, and non-PMU builds provide only limited stubs.

## Test/build signals
Build PowerPC/ADB PMU and non-PMU variants. Platform tests should cover request completion, RTC updates, battery flags, backlight sleep, and suspend/resume ordering.
