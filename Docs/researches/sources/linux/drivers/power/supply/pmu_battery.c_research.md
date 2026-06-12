# Research: sources/linux/drivers/power/supply/pmu_battery.c

## Purpose
This file implements the legacy Apple PMU battery power_supply driver. It registers one AC mains supply and one battery supply per PMU battery, translating global PMU battery state into standard power_supply properties.

## Important APIs/Data Structures
`struct pmu_battery_dev` wraps each registered battery power_supply, its descriptor, a pointer to `struct pmu_battery_info`, a generated name, and a spare integer field. `pbats[]` stores registered battery wrappers, `pmu_ac_desc` describes the AC supply, and `pmu_bat_props[]` lists per-battery properties.

The driver consumes global PMU state: `pmu_power_flags`, `pmu_battery_count`, and `pmu_batteries[]`. `pmu_bat_get_model_name()` maps PMU battery type flags to static model strings.

## Control Flow
Module init creates a simple platform device named `pmu-battery`, registers the AC power_supply, then loops over `pmu_battery_count` to allocate per-battery wrappers, fill a descriptor named `PMU_battery_<n>`, point it at the matching global PMU battery info, and register the battery supply. Error paths unregister already-created supplies and free wrappers.

AC property reads report online when AC is present or no batteries exist. Battery property reads report status from charging and AC flags, presence, model name, energy, current, voltage, and time-to-empty values, converting mWh/mA/mV to micro-unit power_supply values where needed.

Module exit unregisters all battery supplies, frees wrappers, unregisters AC, and unregisters the platform device.

## Dependencies
The driver depends on Apple PMU/ADB headers and globals, platform device registration, dynamic allocation, and the power_supply class. It has no device-tree, regmap, IRQ, or firmware loading dependency in this file.

## Integration Points
It bridges older PMU battery data into `/sys/class/power_supply/pmu-ac` and `PMU_battery_<n>` devices. Consumers are generic power-management userspace and any kernel code using power_supply lookups.

## Risks
The driver reads global PMU state directly and assumes it remains valid for the module lifetime. There is no explicit locking in this file around PMU battery fields, so consistency depends on the PMU subsystem's update model. If allocation fails for one battery, the loop breaks and still reports success unless a later registration error occurs. The status logic treats AC-present and not-charging as full, which may overstate battery state on hardware that can be connected but not full.

## Test/Build Signals
Build with Apple PMU and power_supply support. Runtime signals include platform device creation, `pmu-ac` registration, one `PMU_battery_<n>` per detected battery, correct unit scaling in sysfs, successful cleanup on module unload, and AC/battery status changes reflecting updated global PMU state.
