# Research: sources/linux/include/linux/power/charger-manager.h

## Purpose
Defines charger-manager data structures for coordinating multiple chargers, extcon cable state, battery/fuel-gauge data, thermal limits, and suspend-aware charging policy.

## Important APIs/data structures
Enums describe battery-present data source, polling mode, and battery temperature state. `struct charger_cable` binds extcon connector state to a charger regulator and current limits. `struct charger_regulator` stores regulator consumer state, cable list, externally-controlled policy, and sysfs attributes. `struct charger_desc` is board policy: power-supply names, full-battery thresholds, polling interval, charger regulators, fuel gauge, thermal zone, temperature limits, and max charge/discharge durations. `struct charger_manager` is runtime state with device, descriptor, thermal zone, charger power-supply descriptor, timing, and status.

## Control flow
Platform data describes chargers and policies; charger-manager monitors extcon, power-supply, thermal, and alarms/polling, then enables/disables regulators and updates its aggregate power supply state.

## Dependencies
Depends on power-supply, extcon, alarmtimer, regulators, thermal zones, workqueues, notifiers, and sysfs attributes.

## Integration points
Aggregates charger ICs, GPIO/extcon cable detection, fuel gauges, battery thermal monitoring, suspend alarms, and user-visible power-supply class state.

## Risks
Policy values are safety-sensitive: temperature, current, voltage, and duration thresholds must match hardware. Extcon names and power-supply names are string-coupled. Externally controlled chargers must not be toggled by the manager.

## Test/build signals
Build with power-supply, extcon, and thermal combinations. Runtime tests should cover cable attach/detach, current limit updates, thermal stop/restart, full-battery detection, and suspend polling/alarm behavior.
