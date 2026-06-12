# Research: sources/linux/drivers/net/wireless/realtek/rtw89/ps.c

## Purpose

This file implements power-save handling for the `rtw89` driver. It covers leisure power save (LPS), inactive power save (IPS), low-power HCI mode transitions, firmware acknowledgements for LPS exit, coexistence-triggered LPS control, P2P Notice of Absence firmware programming, and one-shot NoA duration tracking for beacon-filter control.

## Important APIs/Data Structures

- Public entry points include `rtw89_enter_lps()`, `rtw89_leave_lps()`, `rtw89_enter_ips()`, `rtw89_leave_ips()`, `rtw89_recalc_lps()`, `rtw89_process_p2p_ps()`, and the P2P NoA helper family.
- `struct rtw89_lps_parm` is populated for firmware LPS H2C commands with MAC ID, MAC power-save mode, and last RPWM state.
- Driver flags `RTW89_FLAG_LEISURE_PS`, `RTW89_FLAG_LOW_POWER_MODE`, `RTW89_FLAG_INACTIVE_PS`, `RTW89_FLAG_POWERON`, and `RTW89_FLAG_WOWLAN` gate power transitions.
- `rtwdev->ps_mode`, `rtwdev->ps_hang_cnt`, `rtwdev->hci.paused`, `rtwdev->lps_enabled`, `rtwvif_link->last_noa_nr`, `rtwvif_link->p2p_noa`, and `rtwvif_link->noa_once` hold persistent power-save state.
- `struct rtw89_ps_noa_once_handler` uses two delayed wiphy works to mark entry into and exit from a finite P2P NoA duration.

## Control Flow

- LPS entry asserts the wiphy lock, sets `RTW89_FLAG_LEISURE_PS`, sends per-link legacy LPS parameters to firmware, notifies BTC that firmware controls radio state, sends RF/channel or multi-link LPS information depending on firmware feature bits, and optionally enters low-power PS mode if all links allow it.
- LPS exit clears `RTW89_FLAG_LEISURE_PS`, leaves low-power PS mode, reinitializes PHY DM, iterates all VIF links that are station or P2P client roles, sends active LPS parameters, checks firmware/register acknowledgement, restores BTC radio state, runs digital power compensation, and reinitializes TRX protection.
- Low-power PS mode transitions call `rtw89_mac_power_mode_change()` directly unless the selected PS mode is marked as low-power HCI capable and WoWLAN is not active. The HCI path stops queues, flushes TXQ work, pauses HCI, changes MAC/HCI mode, resumes HCI, and schedules NAPI when leaving.
- IPS entry marks inactive power save, deinitializes all VIF links if powered on, and stops the core. IPS exit starts the core if currently off, sets channel state, reinitializes all VIF links, and clears inactive power save.
- P2P NoA processing first disables previously programmed NoA entries, then walks the current `bss_conf->p2p_noa_attr.desc[]` list and sends INIT/UPDATE actions to firmware, toggling TSF32 only for INIT and TERMINATE.
- `rtw89_recalc_lps()` enables LPS only for a single station interface with mac80211 power-save enabled and disables it for MCC or any non-station/multiple-interface case.
- One-shot NoA recalculation reads TSF, scans finite NoA descriptors under RCU, computes earliest begin and latest end, merges with an active previous interval, cancels old delayed work, and queues set/clear work based on microsecond delays.

## Dependencies

- Includes `chan.h`, `coex.h`, `core.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, `reg.h`, `ser.h`, and `util.h`.
- Uses firmware H2C/C2H helpers such as `rtw89_fw_h2c_lps_parm()`, `rtw89_fw_receive_lps_h2c_check()` via C2H register messaging, `rtw89_fw_h2c_rf_ps_info()`, `rtw89_fw_h2c_lps_*()`, `rtw89_fw_h2c_p2p_act()`, `rtw89_fw_h2c_tsf32_toggle()`, and `rtw89_fw_h2c_set_bcn_fltr_cfg()`.
- Uses MAC/core helpers including `rtw89_mac_power_mode_change()`, `rtw89_mac_vif_init()`, `rtw89_mac_vif_deinit()`, `rtw89_mac_port_get_tsf()`, `rtw89_core_start()`, `rtw89_core_stop()`, and `rtw89_set_channel()`.
- Integrates with mac80211 queueing/NAPI, RCU-protected BSS config access, wiphy delayed work, and kernel polling helpers.

## Integration Points

- mac80211 configuration and interface lifecycle call into these APIs through the declarations in `ps.h`.
- Firmware feature bits select different LPS information formats: `BEACON_TRACKING`, `LPS_DACK_BY_C2H_REG`, `LPS_CH_INFO`, and `LPS_ML_INFO_V1`.
- BTC coexistence is notified when radio control moves to firmware on LPS entry and back to WLAN-on state on LPS exit.
- SER integration increments `ps_hang_cnt` on failed leave acknowledgements and reports `MAC_AX_ERR_ASSERTION` after repeated failures.
- P2P NoA integration consumes mac80211 `ieee80211_bss_conf` P2P attributes and emits firmware actions plus locally generated NoA IE content for beacon/probe response use.

## Risks

- Locking context matters: many public functions assert the wiphy lock, while RCU-protected BSS config access is used only around short reads.
- LPS leave is split across firmware command acknowledgement and MAC power-state polling. Either side can fail, increment hang counters, and eventually trigger SER.
- HCI low-power transitions deliberately stop queues, flush TXQ work, pause HCI, and schedule NAPI on leave; changing that order risks dropped or stuck TX/RX processing.
- `rtw89_recalc_lps()` disables LPS for any non-station or multi-station situation, so new interface modes or multi-link behavior must revisit the policy.
- P2P NoA one-shot timing mixes 32-bit descriptor TSF fields with the current TSF high bits. Wrap-around or far-future begin times are handled conservatively but still rely on descriptor sanity.

## Test/Build Signals

- Build signal: this file must compile with firmware, MAC, PHY, coexistence, SER, and mac80211/wiphy APIs visible through its included headers.
- Runtime signal: successful LPS entry/exit should avoid `failed to leave lps state` and `check lps h2c received by firmware fail` logs and should reset `ps_hang_cnt`.
- Runtime signal: IPS transitions should stop and restart the core while restoring channel and VIF state without leaving `RTW89_FLAG_INACTIVE_PS` set after exit.
- P2P signal: NoA descriptor updates should produce matching firmware P2P actions, TSF32 toggles only around INIT/TERMINATE, and beacon filter restoration at the computed NoA end.
