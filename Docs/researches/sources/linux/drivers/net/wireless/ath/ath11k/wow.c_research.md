# Research: sources/linux/drivers/net/wireless/ath/ath11k/wow.c

## Purpose
`wow.c` implements ath11k Wake-on-Wireless-LAN support for mac80211 suspend/resume. It translates cfg80211 WoWLAN requests into firmware WMI wake events, packet patterns, PNO scheduled-scan offload, ARP/NS offload, GTK rekey offload, hardware data filters, keepalive configuration, and host-interface suspend/resume sequencing.

## Important APIs/Data Structures
- `ath11k_wowlan_support` advertises supported wake features: disconnect, magic packet, GTK rekey support/failure, packet pattern limits, and later NLO/net-detect support if firmware exposes it.
- Public entry points are `ath11k_wow_init()`, `ath11k_wow_op_suspend()`, `ath11k_wow_op_resume()`, `ath11k_wow_op_set_wakeup()`, `ath11k_wow_enable()`, and `ath11k_wow_wakeup()`.
- `ath11k_wow_convert_8023_to_80211()` converts cfg80211 Ethernet-style patterns into native Wi-Fi header patterns when the firmware resource config uses native Wi-Fi decap.
- `ath11k_wmi_pno_check_and_convert()` maps `cfg80211_sched_scan_request` into `struct wmi_pno_scan_req`.
- Helper paths configure WMI wake events, bitmap patterns, PNO, ARP/NS offload, GTK rekey offload, hardware data filters, and null-frame keepalive.

## Control Flow
Suspend begins in `ath11k_wow_op_suspend()`: wait for TX completion, take `conf_mutex`, stop RX pktlog/timers, clear stale WoW state, configure requested wakeups, enable protocol offloads, enable hardware filtering, enable keepalive, send firmware WoW enable, stop pktlog again without timer handling, stop CE/DP shadow timers, disable IRQs, and suspend HIF. On failures after wake configuration, it attempts cleanup and may send a wakeup indication.

Resume in `ath11k_wow_op_resume()` reverses the host-side state: resume HIF, enable CE and external IRQs, restart RX pktlog, wake firmware from WoW, clean PNO, clear hardware filters, disable protocol offloads, and disable keepalive. If resume fails while the device was on, it marks the ath11k state restarting; otherwise it reports an unrecoverable state.

Firmware WoW enable waits for `ab->htc_suspend` completion and retries up to `ATH11K_WOW_RETRY_NUM`. Firmware wakeup normally sends `ath11k_wmi_wow_host_wakeup_ind()` and waits for `ab->wow.wakeup_completed`; hardware with `smp2p_wow_exit` skips this WMI wake indication because exit is handled by SMP2P.

## Dependencies
The file includes Linux delay support, mac80211, and ath11k `mac.h`, `core.h`, `hif.h`, `debug.h`, `wmi.h`, `wow.h`, and `dp_rx.h`. It depends on `ar->conf_mutex` for vdev list stability, firmware WMI services (`WMI_TLV_SERVICE_WOW`, `WMI_TLV_SERVICE_NLO`), mac80211/cfg80211 WoWLAN structures, and HIF/DP/CE suspend primitives.

## Integration Points
- mac80211 uses the operation entry points through ath11k HW ops when WoW is available.
- WMI integration provides firmware wake event, pattern, PNO, ARP/NS, GTK rekey, hardware filter, keepalive, enable, and wakeup commands.
- Data path integration stops/restarts RX pktlog and shadow timers around suspend.
- HIF integration disables/enables interrupts and transitions the bus to suspend/resume.
- Device wake capability is exposed through `device_set_wakeup_capable()` and controlled by `ath11k_wow_op_set_wakeup()`.

## Risks
- Suspend/resume error handling is delicate: partial configuration must be cleaned without losing the ability to wake or recover the device.
- Pattern conversion for native Wi-Fi changes offsets and lengths; bad bounds handling can produce firmware-visible invalid patterns.
- PNO conversion validates SSIDs and channel counts, but errors from `ath11k_wmi_wow_config_pno()` inside the no-error branch are not propagated in this file.
- WoW completion waits are timeout-sensitive and depend on firmware events being delivered before IRQ/HIF state changes.
- The function returns `ret ? 1 : 0` from suspend, which preserves mac80211-style nonzero failure but loses exact negative errno values.

## Test/Build Signals
- Build requires `CONFIG_PM` for this implementation; without it, `wow.h` provides stubs.
- Functional signals include successful WoW service detection, suspend without timeout waiting for HTC suspend, resume without restart, wake from magic packet/disconnect/pattern/NLO, and GTK rekey information preserved across resume.
- Regression signals include HIF suspend failure, IRQ not re-enabled on resume, repeated `htc suspend not complete`, stale PNO after resume, or firmware rejecting wake patterns.
