# Research: sources/linux/drivers/power/supply/charger-manager.c

## Purpose
This file implements the generic charger-manager platform driver. It coordinates one battery fuel gauge, one or more charger status power supplies, charger regulator consumers, extcon cable notifications, thermal policy, full-battery detection, duration limits, polling, and suspend wakeup monitoring into a synthetic battery power supply.

## Important APIs/Data Structures
The driver operates on `struct charger_manager`, `struct charger_desc`, `struct charger_regulator`, and `struct charger_cable` from `linux/power/charger-manager.h`. Global state includes `cm_list`, `cm_timer`, `cm_wq`, `cm_monitor_work`, `setup_polling`, suspend flags, and polling deadlines.

Important functions include `is_batt_present()`, `is_ext_pwr_online()`, `is_charging()`, `is_full_charged()`, `try_charger_enable()`, `cm_check_thermal_status()`, `cm_get_target_status()`, `_cm_monitor()`, `cm_monitor()`, `charger_get_property()`, `charger_manager_register_extcon()`, `charger_manager_prepare_sysfs()`, `of_cm_parse_desc()`, `charger_manager_probe()`, remove, PM callbacks, and late init/exit functions. The exported user surface is a power supply based on `psy_default` plus per-charger sysfs groups.

## Control Flow
Late init creates a freezable workqueue, initializes delayed monitor work, and registers the platform driver. Probe obtains platform data or parses DT, validates charger regulators, charger status supplies, fuel gauge, polling settings, and duration limits, builds the synthetic power-supply property list from available fuel-gauge properties, initializes thermal data, creates per-regulator sysfs groups, registers the power supply, obtains regulator consumers, registers extcon notifiers for each cable, adds the manager to the global list, runs an initial monitor, and schedules polling setup.

Monitoring computes the target battery status. Without external power it reports discharging; with emergency thermal stop it disables charging unless the discharge-duration timeout asks to retry; while charging it detects full state from voltage, SOC, or full capacity and enforces charging-duration limits. `try_charger_enable()` enables or disables all non-externally-controlled charger regulators and force-disables regulators on abnormal stop. Polling chooses the minimum interval among managers that need it. Extcon notifications set cable attached state, optionally set regulator current limits, and trigger immediate monitor work. Suspend either blocks suspend when charging without an alarm source or arms an alarm for in-suspend monitoring, then restores normal polling on resume completion.

## Dependencies
The file depends on power-supply APIs, regulator consumer APIs, extcon, platform devices, OF parsing, thermal zones when enabled, alarm timers/RTC, freezable workqueues, sysfs attribute groups, PM callbacks, and charger-manager platform data definitions.

## Integration Points
The manager sits above existing charger and fuel-gauge power supplies referenced by name. It controls charger regulators by name, consumes extcon cable state and cable current limits, optionally reads a thermal zone instead of fuel-gauge temperature, exposes a synthetic battery supply named by `cm-name` or `battery`, and creates `charger.N` sysfs groups for regulator name/state/external-control policy.

## Risks
This driver depends heavily on named cross-device links; probe fails or behavior degrades if charger supplies, fuel gauge, regulators, extcon devices, or thermal zones are not registered when expected. Global polling and alarm state is shared across all charger-manager instances. Regulator force-disable on abnormal conditions can surprise other consumers. The externally-controlled sysfs path must keep at least one charger under manager control. DT parsing accepts many optional thresholds, so missing or inconsistent policy can disable safety checks or full-battery detection. Suspend behavior differs depending on alarmtimer availability and charging state.

## Test/Build Signals
Build signals are successful compilation with charger-manager headers, regulators, power-supply, extcon, optional thermal, and alarmtimer support. Runtime signals include late init creating `charger_manager` workqueue, successful registration of the synthetic power supply and charger sysfs groups, extcon cable attach/detach setting current limits and triggering monitor work, thermal overheat/cold states disabling chargers and reporting health, full-battery and duration thresholds changing status, polling interval validation and scheduling, and suspend prepare/complete paths arming or canceling the wakeup alarm.
