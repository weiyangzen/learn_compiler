# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/tt.c

## Purpose
`tt.c` implements thermal throttling, critical temperature kill handling, firmware temperature measurement, temperature threshold reporting, and Linux thermal-zone/cooling-device integration for iwlwifi MVM.

## Important APIs/data structures
- Public APIs include `iwl_mvm_enter_ctkill()`, `iwl_mvm_temp_notif()`, `iwl_mvm_ct_kill_notif()`, `iwl_mvm_get_temp()`, `iwl_mvm_tt_tx_backoff()`, `iwl_mvm_tt_handler()`, `iwl_mvm_ctdp_command()`, `iwl_mvm_send_temp_report_ths_cmd()`, `iwl_mvm_thermal_initialize()`, and `iwl_mvm_thermal_exit()`.
- Thermal state lives in `mvm->thermal_throttle`, including throttle flags, dynamic SMPS state, CT-kill exit work, configured thresholds, min TX backoff, current TX backoff, and cTDP budget.
- Default policy is `iwl_mvm_default_tt_params`, with CT-kill, dynamic SMPS, TX protection, and TX backoff thresholds.
- Firmware command/notification structures include DTS measurement trigger/notification/response, CT kill notification, thermal management backoff, cTDP config, and temperature reporting thresholds.
- Under `CONFIG_THERMAL`, the file registers thermal zone and cooling device operations.

## Control flow
- CT-kill notification enters `iwl_mvm_enter_ctkill()`, sets hardware CT-kill state, clears local throttling state when firmware does not own thermal throttling, and schedules delayed exit checks unless temperature test mode is active.
- Exit work either exits CT-kill immediately for firmware-managed throttling or restarts the device enough to read temperature, exits when below threshold, and reschedules otherwise.
- Temperature notifications are parsed defensively, ignored during CT-kill, and either feed the local thermal-throttling state machine or update Linux thermal trips for firmware-managed thermal mode.
- `iwl_mvm_tt_handler()` evaluates current temperature against configured thresholds, toggles dynamic SMPS across active station interfaces, enables/disables TX protection per station, updates firmware TX backoff, and tracks whether throttling is active.
- `iwl_mvm_get_temp()` chooses command-response or command-plus-notification flow depending on firmware command version.
- cTDP commands translate thermal cooling state into a linear power budget and send `CTDP_CONFIG_CMD`.
- Initialization copies platform/default parameters, computes maximum power budget from RF type and BIOS limits, initializes delayed work, registers thermal devices when configured, and marks thermal init complete. Exit cancels work and unregisters devices.

## Dependencies
- Depends on MVM firmware state, command helpers, notification wait infrastructure, device start/stop helpers, station iteration, SMPS updates, TX protection, BIOS power-limit lookup, and RF ID macros.
- Uses Linux sort helpers and, conditionally, the Linux thermal framework.
- Uses mutex locking for firmware commands and workqueue context for CT-kill exit polling.

## Integration points
- Firmware notification dispatch calls `iwl_mvm_temp_notif()` and `iwl_mvm_ct_kill_notif()`.
- Station management is integrated through per-station TX protection updates.
- mac80211 interface iteration is used to apply dynamic SMPS to station interfaces.
- Linux thermal core can read temperatures, set trip points, and drive cTDP cooling states.
- Initialization/exit are part of MVM device bring-up and teardown.

## Risks
- CT-kill recovery may need to temporarily start firmware to read temperature; failure paths reschedule and must preserve mutex/work ordering.
- Firmware-managed and driver-managed thermal throttling have different responsibilities; capability detection must remain accurate.
- Threshold values mix Celsius and millidegree Celsius depending on Linux thermal APIs, so conversions must stay correct.
- cTDP budget calculation assumes valid configured maximum and bounded cooling state.
- Thermal notification version differences require minimum-length validation before reading newer fields.

## Test/build signals
- Build coverage varies with `CONFIG_THERMAL`; both thermal-enabled and thermal-disabled builds matter.
- Runtime signals include temperature debug logs, CT-kill enter/exit logs, DTS command responses/timeouts, thermal trip notifications, cTDP command status, and TX backoff command failures.
- Functional validation should cover temperature measurement command versions, CT-kill notification/recovery, threshold reporting, dynamic SMPS transitions, TX protection, TX backoff, thermal zone trip updates, and cooling-device state changes.
