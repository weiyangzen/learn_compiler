# Research: sources/linux/drivers/net/wireless/realtek/rtw88/ps.c

## Purpose

This file implements rtw88 idle power save (IPS), leisure power save (LPS), deep LPS transitions, firmware power-mode handshakes, and LPS eligibility recalculation across active virtual interfaces.

## Important APIs/Data Structures

- Public IPS APIs: `rtw_enter_ips()` and `rtw_leave_ips()`.
- Public LPS APIs: `rtw_power_mode_change()`, `rtw_enter_lps()`, `rtw_leave_lps()`, `rtw_leave_lps_deep()`, `rtw_get_lps_deep_mode()`, and `rtw_recalc_lps()`.
- `struct rtw_lps_conf` fields are updated for mode, RF state, awake interval, RLBM, smart PS, and port ID.
- Firmware handshake uses `rtwdev->hci.rpwm_addr`, `rtwdev->hci.cpwm_addr`, `BIT_RPWM_TOGGLE`, `POWER_MODE_*` bits, and `rtwdev->lps_leave_check` completion.
- `struct rtw_vif_recalc_lps_iter_data` tracks whether exactly one station VIF is eligible for LPS.

## Control Flow

- Entering IPS checks `RTW_FLAG_POWERON`, notifies coexistence, stops the core, and enables HCI link power save.
- Leaving IPS disables HCI link power save, calls `rtw_core_start()` through `rtw_ips_pwr_up()`, restores the current channel, then iterates all VIFs to restore port configuration registers.
- `rtw_power_mode_change()` toggles RPWM, sets LCLK/PG/TX_WAKE/ACK request bits as needed, writes the request, and polls CPWM for firmware acknowledgement. Timeout is treated as a serious firmware/hardware fault and triggers debug dump.
- Entering LPS sets `RTW_MODE_LPS`, records the port, updates firmware power mode to RF off with smart PS parameters, enables HCI link PS, sets `RTW_FLAG_LEISURE_PS`, then optionally sends PG info and enters deep PS through HCI.
- Leaving LPS first leaves deep PS when needed, then restores active mode/all-on state, disables link PS, sends firmware power mode, waits for firmware to finish leaving LPS by C2H completion or `REG_TCR` polling, clears LPS flags, and notifies coexistence.
- `rtw_recalc_lps()` counts station interfaces, including a new VIF candidate when provided. LPS is enabled only when there is exactly one station VIF and that VIF has mac80211 PS enabled; otherwise it disables PS and forces LPS leave.

## Dependencies

- Core lifecycle and channel helpers from `main.h`/`main.c`.
- Register definitions from `reg.h`, firmware power-mode and PG commands from `fw.h`, HCI link/deep power operations, MAC state, coexistence notifications, and debug logging.
- mac80211 VIF iteration through `rtw_iterate_vifs()`.

## Integration Points

- The core watchdog calls `rtw_enter_lps()` when traffic is below threshold and LPS is enabled, and calls `rtw_leave_lps()` before dynamic PHY work.
- Scan, TX, channel, and stop paths leave LPS or IPS before accessing hardware that may be asleep.
- PCI implements the HCI-specific `deep_ps` and `link_ps` operations used here; USB/SDIO provide their own HCI behavior.
- Firmware features select leave-LPS confirmation style (`FW_FEATURE_LPS_C2H`) and TX wake support.
- Coexistence receives IPS and LPS enter/leave notifications to adjust Bluetooth/Wi-Fi arbitration.

## Risks

- Public LPS entry/leave APIs assert `rtwdev->mutex` is held. Calling them without the mutex breaks the power-state and register-access serialization contract.
- Firmware acknowledgement timeouts indicate the device may be locked in deep sleep or firmware may be unresponsive; ignoring them risks later register accesses against sleeping hardware.
- IPS stop/start reuses broad core lifecycle paths. Errors leaving IPS can leave HCI link PS disabled but core not running.
- LPS eligibility intentionally rejects non-station or multi-station scenarios. Relaxing that without firmware support can break beacon interval handling.
- Deep PS requires ordinary LPS first; the file logs but does not force correctness if lower layers call deep PS out of order.

## Test/Build Signals

- Build signal: exported `rtw_power_mode_change()` and declared PS functions must match `ps.h` and HCI implementations.
- Runtime signal: successful idle entry/leave, LPS flag transitions, coexistence notifications, and firmware leave-LPS completions indicate the state machine is working.
- Failure signal: `firmware failed to ack driver`, `firmware failed to leave lps state`, leave-IPS errors, and unexpected hardware access failures after sleep point to PS handshake issues.
