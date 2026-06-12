# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_pwrctrl.c

## Purpose

`rtw_pwrctrl.c` implements RTL8723BS power-management control. It manages inactive power save (IPS), leisure power save (LPS), firmware power state transitions through RPWM/CPWM, task-alive accounting for command and transmit paths, wakeup from power save, and user-visible IPS/LPS mode changes.

The file is the adapter and device-object power gatekeeper. It decides when the device may power down while unassociated, when an associated station can enter firmware LPS, when traffic should force LPS exit, and how active driver tasks request enough firmware wakefulness to do I/O.

## Important APIs and Data Structures

- `struct pwrctrl_priv` is the central state object. This file updates `rf_pwrstate`, `change_rfpwrstate`, IPS/LPS counters, `bips_processing`, `ps_processing`, `bpower_saving`, `bkeepfwalive`, `pwr_mode`, `power_mgnt`, `bLeisurePs`, `rpwm`, `cpwm`, `tog`, `cpwm_tog`, `alives`, `ps_deny`, suspend flags, timers, and work items.
- IPS APIs: `_ips_enter()`, `ips_enter()`, `_ips_leave()`, and `ips_leave()` wrap power-down/up transitions and Bluetooth-coexistence notifications.
- Periodic idle evaluation: `rtw_ps_processor()` checks deny bits, suspend state, requested IPS mode, unassociated idleness, and TX buffer emptiness before entering IPS.
- LPS APIs: `rtw_set_ps_mode()`, `LPS_Enter()`, `LPS_Leave()`, `LeaveAllPowerSaveModeDirect()`, `LeaveAllPowerSaveMode()`, and `LPS_Leave_check()`.
- Firmware power-state synchronization: `rtw_set_rpwm()` writes requested power level, waits for CPWM toggle acknowledgement when needed, and arms `pwr_rpwm_timer`; `cpwm_int_hdl()` consumes firmware CPWM reports.
- Task-alive APIs: `rtw_register_task_alive()`, `rtw_unregister_task_alive()`, `rtw_register_tx_alive()`, `rtw_unregister_tx_alive()`, `rtw_register_cmd_alive()`, and `rtw_unregister_cmd_alive()`.
- Initialization and policy APIs: `rtw_init_pwrctrl_priv()`, `rtw_set_ips_deny()`, `_rtw_pwr_wakeup()`, `rtw_pm_set_lps()`, `rtw_pm_set_ips()`, `rtw_ps_deny()`, `rtw_ps_deny_cancel()`, and `rtw_ps_deny_get()`.

## Control Flow

For IPS, `rtw_ps_processor()` is triggered by the power-state check timer via `rtw_ps_cmd()`. It takes the power lock long enough to inspect deny bits, skips suspend, marks `ps_processing`, checks `ips_mode_req`, then calls `rtw_pwr_unassociated_idle()`. That helper rejects IPS when the adapter or buddy adapter is associated, scanning, linking, under WPS, AP/ad-hoc active, power saving already, inside an IPS deny window, or still has outstanding TX buffers. Every fourth check while RF is on, `rtw_ps_processor()` sets `change_rfpwrstate = rf_off` and calls `ips_enter()`.

`ips_enter()` notifies BT coexistence, locks `pwrctrl_priv.lock`, and calls `_ips_enter()`. The internal path synchronizes `ips_mode` with `ips_mode_req`, increments counters, optionally keeps firmware alive for `IPS_LEVEL_2`, calls `rtw_ips_pwr_down()`, and marks RF off. `ips_leave()` reverses this through `_ips_leave()`, calling `rtw_ips_pwr_up()`, restoring RF-on state, clearing keep-firmware-alive and power-saving flags, and notifying BT coexistence on success.

For LPS, `LPS_Enter()` first rejects BT-controlled LPS and multi-interface association cases, then uses `PS_RDY_CHECK()` to ensure the adapter is not suspended, recently delayed, scanning, linking, AP/ad-hoc, scan-denied, missing 802.1X group keys, or disallowed by cfg80211 power management. After two idle checks it calls `rtw_set_ps_mode()` with the registry-selected power mode. `LPS_Leave()` calls `rtw_set_ps_mode(... PS_MODE_ACTIVE ...)` and optionally waits for firmware RF-on confirmation through `LPS_RF_ON_check()`.

`rtw_set_ps_mode()` is the main firmware LPS programming path. Under `pwrctrl_priv.lock`, active mode requests raise RPWM to `PS_STATE_S4`, send `HW_VAR_H2C_FW_PWRMODE`, clear `fw_current_in_ps_mode`, and notify coexistence. Non-active mode requests verify readiness or BT ownership, set `pwr_mode`, `smart_ps`, `bcn_ant_mode`, send the firmware power-mode command, choose an RPWM target based on live tasks and BT policy, and call `rtw_set_rpwm()`.

`rtw_set_rpwm()` normalizes the requested PS state, avoids redundant transitions, handles stopped/surprise-removed devices, sets the toggle bit and `PS_ACK` when entering S2 or deeper, writes `HW_VAR_SET_RPWM`, and either polls `HW_VAR_CPWM` for the toggle bit or directly updates `cpwm`. If the ack does not arrive, `pwr_rpwm_timer` schedules `rpwmtimeout_workitem_callback()`, which retries or fakes S2 when register state indicates the firmware is awake.

Task-alive registration is a reference-like mechanism around firmware wake level. Command/TX/generic tasks set bits in `pwrctrl_priv.alives`; if firmware is in PS mode and `cpwm` is below S2, the code raises RPWM and may return `_FAIL` until CPWM catches up. Unregister paths clear the bit and, when no live work remains, request S0 or BT-required S2.

Wakeup flow enters through `_rtw_pwr_wakeup()`. It leaves all power-save modes, extends the IPS deny deadline, waits briefly for active power/suspend processing to clear, rejects system suspend and autosuspend-with-closed-netdev cases, leaves IPS if RF is off, and validates driver/hardware-ready flags before returning.

## Dependencies

The file depends on `drv_types.h`, `hal_data.h`, Linux jiffies/timers/workqueue primitives, Realtek HAL power hooks, MLME state helpers, TX buffer counts, command enqueue helpers, and BT coexistence policy functions.

Important external calls include `rtw_ips_pwr_down()`, `rtw_ips_pwr_up()`, `rtw_ps_cmd()`, `rtw_lps_ctrl_wk_cmd()`, `rtw_hal_get_hwreg()`, `rtw_hal_set_hwreg()`, `rtw_read8()`, `hal_btcoex_IpsNotify()`, `hal_btcoex_LpsNotify()`, `hal_btcoex_IsBtControlLps()`, `hal_btcoex_IsLpsOn()`, `hal_btcoex_IsBtDisabled()`, `hal_btcoex_LpsVal()`, `check_fwstate()`, `rtw_cfg80211_pwr_mgmt()`, and completion objects in command and transmit subsystems.

## Integration Points

- MLME link state controls IPS/LPS eligibility through `check_fwstate()` and `_FW_LINKED`, scan, AP, ad-hoc, WPS, and linking bits.
- TX and command threads call the register/unregister alive APIs to wake firmware before touching queues, FIFOs, or command paths.
- RX/TX traffic accounting can call `traffic_check_for_leave_lps()` to enqueue an LPS leave command when traffic exceeds thresholds.
- `rtw_mlme_ext.c` calls `rtw_lps_ctrl_wk_cmd()` around connect/disconnect/scan and issues null-data frames that interact with power-save state.
- HAL owns the real hardware transitions; this file sequences host-side state, RPWM writes, CPWM reads, and firmware power-mode H2C commands.
- Bluetooth coexistence can veto or reshape IPS/LPS transitions and force minimum power levels.

## Risks

- Correctness depends on `pwrctrl_priv.lock` discipline. Some comments explicitly require callers to hold the lock before reading deny bits or calling RPWM helpers.
- `traffic_check_for_leave_lps()` uses static counters shared across calls, which is simple but not per-adapter and can be surprising if multiple adapters use the path.
- Busy-wait loops using `mdelay()` and polling CPWM can block for up to timeout periods; this is acceptable only in the intended contexts.
- Power-state decisions combine MLME state, TX buffer counts, suspend flags, buddy adapter state, BT coexistence, and cfg80211 policy. Missing one predicate can cause power-down during active work or prevent power save entirely.
- Timeout recovery can synthesize CPWM S2 under some register conditions, which keeps forward progress but may hide firmware acknowledgement problems.
- `_rtw_pwr_wakeup()` mutates to the primary adapter after leaving LPS; multi-interface behavior depends on the device-object relationships being valid.

## Test and Build Signals

- Build signal: this file must compile with the RTL8723BS HAL, MLME, command, TX, and BT coexistence definitions that provide power constants and adapter conversion helpers.
- IPS test signals include unassociated idle entry, wakeup on scan/join/open, IPS deny windows, and no IPS when TX buffers are outstanding.
- LPS test signals include entering LPS after association idle time, leaving LPS on RX/TX traffic, leaving all power-save modes before disconnect/scan, and firmware RF-on confirmation.
- Task-alive signals include command and TX threads successfully waking firmware from low power, completing waits on CPWM interrupts, and dropping back to S0/S2 after unregister.
- Suspend/autosuspend signals include rejecting wake during system suspend, respecting internal autosuspend/net-closed state, and avoiding deadlocks while `ps_processing` or `bInSuspend` are active.
