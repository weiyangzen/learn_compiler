# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/thermal.c

## Purpose
`thermal.c` implements MLD thermal handling: CT kill entry/exit, temperature notifications, firmware temperature-threshold configuration, optional Linux thermal-zone/cooling-device integration, and cTDP power-budget control.

## Important APIs/Data Structures
Public APIs are `iwl_mld_handle_ct_kill_notif()`, `iwl_mld_handle_temp_notif()`, `iwl_mld_config_temp_report_ths()`, `iwl_mld_config_ctdp()` under `CONFIG_THERMAL`, `iwl_mld_thermal_initialize()`, and `iwl_mld_thermal_exit()`. Internal thermal callbacks implement get temperature, set trip temperature, cooling max/current/set state, and registration/unregistration. Constants define 20 cTDP steps, 150 mW minimum budget, and a 5-second CT kill duration.

## Control Flow
CT kill notification logs firmware temperature details, marks CT kill active, and schedules delayed exit work. Temperature notifications ignore non-trip reports, validate threshold index, and update the thermal zone if present. Threshold configuration compresses and sorts thermal trips before sending `TEMP_REPORTING_THRESHOLDS_CMD`. Cooling-state changes compute a linear budget from maximum to minimum and send `CTDP_CONFIG_CMD`. Initialization sets delayed work, derives power budget from RF type/BIOS/defaults, and registers thermal devices.

## Dependencies
The file depends on `fw/api/phy.h`, `thermal.h`, `mld.h`, `hcmd.h`, Linux thermal APIs under `CONFIG_THERMAL`, `sort()`, wiphy work/locking, BIOS power-limit helpers, and transport RF-ID macros.

## Integration Points
It integrates firmware PHY notifications with Linux thermal core, driver ctkill state, and platform power budgeting. It also provides threshold commands during thermal trip changes and startup.

## Risks
Conditional compilation means non-`CONFIG_THERMAL` builds still send empty threshold commands but skip thermal devices. Power-budget defaults are RF-type dependent and may be wrong for new RF IDs. Thermal callbacks must avoid firmware commands when `fw_status.running` is false.

## Test/Build Signals
No listed KUnit suite covers thermal behavior. Build signals include both `CONFIG_THERMAL` and non-thermal compile paths. Runtime signals are CT kill logs, thermal-zone updates, successful threshold/CTDP commands, and correct cleanup of delayed work/devices.
