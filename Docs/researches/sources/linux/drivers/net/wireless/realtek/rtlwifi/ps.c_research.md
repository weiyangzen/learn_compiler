# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/ps.c

## Purpose
`ps.c` implements rtlwifi power-save behavior: full NIC enable/disable, inactive power save (IPS), firmware-controlled leisure power save (FW LPS), software LPS, P2P Notice of Absence parsing, and P2P power-save firmware commands.

## Important APIs/Data Structures
- Public NIC power APIs are `rtl_ps_enable_nic()` and `rtl_ps_disable_nic()`.
- IPS APIs are `rtl_ips_nic_off()`, `rtl_ips_nic_off_wq_callback()`, and `rtl_ips_nic_on()`.
- LPS APIs are `rtl_lps_enter()`, `rtl_lps_leave()`, `rtl_lps_set_psmode()`, and `rtl_lps_change_work_callback()`.
- SW LPS APIs include `rtl_swlps_beacon()`, `rtl_swlps_rf_awake()`, `rtl_swlps_rf_sleep()`, `rtl_swlps_wq_callback()`, and `rtl_swlps_rfon_wq_callback()`.
- P2P APIs are `rtl_p2p_info()` and `rtl_p2p_ps_cmd()`.
- Central state lives in `struct rtl_ps_ctl`, `struct rtl_mac`, `struct rtl_hal`, and `struct rtl_p2p_ps_info`.

## Control Flow
NIC enable resets PCI TRX rings when applicable, calls hardware init, restores retry/channel/bandwidth settings, enables interrupts, and restarts the watchdog. NIC disable stops deferred work, disables interrupts/tasklets, and disables hardware.

IPS off is scheduled with a delay, then the work callback verifies station mode, no P2P use, no link, hardware running, no key setting, and IPS enabled before setting RF off and notifying BT coexistence. IPS on cancels pending off work, checks RF state and RF-off reason, then restores RF on and notifies coexistence.

FW LPS entry is gated by link state, no adhoc, not busy, no key setting, and enough time after DHCP/ARP/EAPOL activity. It sends firmware LPS actions through `set_hw_reg(HW_VAR_FW_LPS_ACTION)` and notifies coexistence. SW LPS parses beacons/TIM, schedules RF sleep if no buffered multicast, and schedules RF wake before DTIM.

P2P handling parses beacon/probe response/action vendor IEs for P2P NoA attributes, updates NoA/CTWindow state, and sends `HW_VAR_H2C_FW_P2P_PS_OFFLOAD` commands for enable, disable, scan, scan done, and all-stations-sleep states.

## Dependencies
The file depends on `wifi.h`, `base.h`, `ps.h`, exported kernel workqueue/timer primitives, mac80211 frame helpers, `rtl_find_ie()`, BT coexistence hooks, and hardware callbacks in `rtlpriv->cfg->ops` and `rtlpriv->intf_ops`.

## Integration Points
- `core.c` calls IPS/LPS from mac80211 config, scan, suspend, stop, and association paths.
- `pci.c` calls LPS leave on traffic and exposes ASPM callbacks used here.
- RX processing calls `rtl_swlps_beacon()` and `rtl_p2p_info()` for incoming frames.
- Firmware/hardware-specific code implements RF power state, LPS action, P2P offload, interrupt, and ASPM behavior.

## Risks
- RF state changes are serialized with `rf_ps_lock` and timeout loops; mistakes can leave `rfchange_inprogress` stuck.
- SW LPS wake delay subtracts 40 ms from beacon interval math, so unusual DTIM/beacon values can produce fragile timing.
- P2P IE parsing uses raw pointer arithmetic and packed little-endian fields; malformed frames must remain bounded by length checks.
- IPS must avoid running during key programming, scanning, P2P, and linked states to prevent disconnects or hardware stalls.

## Test/Build Signals
- Build requires power-save declarations in `ps.h` and hardware ops for RF/LPS/P2P register variables.
- Runtime signals include RF state transitions without timeout warnings, correct wake/sleep behavior around beacons, preserved association during scans, and BT coexistence notifications during IPS/LPS.
