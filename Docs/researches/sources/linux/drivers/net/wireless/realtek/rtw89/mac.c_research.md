# Research: sources/linux/drivers/net/wireless/realtek/rtw89/mac.c

## Purpose

`mac.c` is the central MAC-layer implementation for Realtek `rtw89` WLAN chips in the AX generation path. It programs MAC/DMAC/CMAC registers, owns the bring-up and shutdown sequence around firmware download, configures packet-buffer quotas and host flow control, initializes transmit/receive datapath blocks, handles virtual-interface port programming, dispatches firmware C2H events, and exposes AX-generation operation hooks through `rtw89_mac_gen_ax`.

The file is hardware-facing rather than algorithmic application logic. Most functions validate that the relevant MAC block is enabled, write register fields, poll readiness bits, and then return Linux error codes for callers to propagate. It also contains debug and recovery support for SER, quota loss, TX queue drain, and per-block interrupt mask setup.

## Important APIs and Data Structures

- `rtw89_mac_gen_ax` is the integration object for AX chips. It binds AX register addresses, port layout, MU-MIMO GID addresses, feature masks, firmware-download hooks, DLE/HFC helpers, C2H scan hooks, WoW configuration, beamforming association logic, and diagnostic callbacks into `struct rtw89_mac_gen_def`.
- `rtw89_mac_size` is a large sizing table for HFC precedence/page quotas and DLE WDE/PLE quota profiles across chip/HCI/WoW modes.
- `rtw89_mac_mem_base_addrs_ax` maps `enum rtw89_mac_mem_sel` to indirect memory base addresses used by `rtw89_mac_mem_read()` and `rtw89_mac_mem_write()`.
- DLE control structures include `struct rtw89_mac_dle_dfi_ctrl`, `struct rtw89_mac_dle_dfi_quota`, `struct rtw89_mac_dle_dfi_qempty`, `struct rtw89_dle_mem`, WDE/PLE quota structs, and `struct rtw89_dle_info`.
- Host flow control uses `struct rtw89_hfc_param`, `struct rtw89_hfc_param_ini`, `struct rtw89_hfc_ch_cfg`, `struct rtw89_hfc_pub_cfg`, `struct rtw89_hfc_prec_cfg`, and per-channel/public usage info.
- Power sequencing uses `struct rtw89_pwr_cfg` command arrays and dispatches by HCI type to PCIE/USB/SDIO interface masks.
- VIF and port configuration is centered on `struct rtw89_vif_link`, `struct rtw89_port_reg`, and `rtw89_port_base_ax`, with helpers for beacon timing, TSF, net type, BSS color, MBSSID, and beacon TX/RX reporting.
- Firmware event handling uses C2H handler arrays by class: `rtw89_mac_c2h_info_handler`, `rtw89_mac_c2h_ofld_handler`, `rtw89_mac_c2h_mcc_handler`, `rtw89_mac_c2h_misc_handler`, `rtw89_mac_c2h_mlo_handler`, `rtw89_mac_c2h_mrc_handler`, `rtw89_mac_c2h_wow_handler`, and `rtw89_mac_c2h_ap_handler`.
- Exported APIs include MAC error status access, power and BB/RF controls, scheduler TX pause/resume, coexistence grant/control-path helpers, VIF add/remove, port update/TSF read, RTS threshold update, packet drop, WoW CPU-IO RX, TX time/retry controls, and the AX MAC generation descriptor.

## Control Flow

Initialization is staged. `rtw89_mac_preinit()` powers on the MAC via `rtw89_mac_pwr_on()` and optional `mac_func_en`. `rtw89_mac_init()` then calls `rtw89_mac_partial_init()`, enables BB/RF, runs `mac->sys_init()`, runs `mac->trx_init()`, initializes feature-specific firmware state, calls HCI post-init if present, and sends early firmware H2C configuration. On failure it powers the MAC off.

`rtw89_mac_partial_init()` enables HCI DMA TX/RX, optionally preinitializes BB for chips with a BB MCU, preinitializes DMAC for firmware download, lets HCI-specific code run, and downloads normal firmware. DMAC preinit enables minimal HCI/DMAC functions, sets DLE to firmware-download quota mode, and initializes HFC with only H2C flow control.

Runtime TRX initialization is handled by `trx_init_ax()`. It initializes DLE, preload, HFC, station scheduler, MPDU processing, and security engine through `dmac_init_ax()`, initializes CMAC0 through `cmac_init_ax()`, optionally enables DBCC/band1 if the active quota mode supports it, enables DMAC/CMAC interrupt masks, enables top-level error IMRs, and programs host release-report mode.

Power management flows through `rtw89_mac_power_switch()`. It handles USB boot-mode cleanup, leaves power-save mode when firmware is ready, resets power state on power-on, runs chip power-on/off sequences or chip callbacks, updates driver flags, updates the coexistence scoreboard, clears always-on interrupts, and resets PHY entity state on power-off. Low-power firmware handshakes use RPWM/CPWM sequence numbers in `rtw89_mac_power_mode_change()` and `rtw89_mac_notify_wake()`.

DLE/HFC setup has explicit validation. `rtw89_mac_dle_init()` checks DMAC enablement, selects a DLE profile with `get_dle_mem_cfg()`, verifies expected FIFO usage, disables DLE, enables DLE clocks, programs WDE/PLE page layout, applies quotas, re-enables DLE, and polls WDE/PLE ready bits. `rtw89_mac_hfc_init()` resets HFC parameters if requested, disables HFC, validates/programs each DMA channel and public-page group, applies mix/H2C config, re-enables flow control, and refreshes usage counters.

VIF setup uses `rtw89_mac_vif_init()`: update the hardware port, initialize direct DMAC/CMAC table slots when applicable, unpause the MAC ID, tell firmware to create the role and join info, initialize CAM state, send CAM H2C, and send default CMAC/DMAC table H2Cs. `rtw89_mac_port_update()` is a deterministic sequence of port register writes ending with TSF resync, delayed beacon-early programming, and beacon PSR reporting setup. Deinit reverses the firmware role/CAM state.

C2H handling splits atomic suitability from actual dispatch. `rtw89_mac_c2h_chk_atomic()` says which event classes/functions may run in interrupt context and does lightweight scan-stop completion tagging for scan events. `rtw89_mac_c2h_handle()` selects the handler table by class and invokes the function-specific handler if present. Handlers complete wait conditions for H2C done ACKs, packet offload, scans, MCC/MRC/MLO, WoW AOAC reports, and AP power-save notifications; other handlers update mac80211 state such as beacon loss, RSSI CQM, queues, station PS state, and TX status.

Error and recovery control flows are register/poll based. `rtw89_mac_get_err_status()` polls firmware error status, dumps diagnostic state for non-suppressed SER conditions, and returns a mapped error value. `rtw89_mac_set_err_status()` validates the error code, waits for the firmware halt mailbox to clear, writes the new error, and triggers firmware handling unless prehandled L1 recovery owns it. Dedicated dump helpers read many DMAC/CMAC block registers keyed by error bits and chip ID.

## Dependencies

The file includes local rtw89 headers: `cam.h`, `chan.h`, `debug.h`, `efuse.h`, `fw.h`, `mac.h`, `pci.h`, `phy.h`, `ps.h`, `reg.h`, `ser.h`, and `util.h`. The implementation depends heavily on register definitions and bit masks from `reg.h`, MAC structures/prototypes from `mac.h`, firmware H2C/C2H interfaces from `fw.h`, CAM lifecycle functions from `cam.h`, channel helpers from `chan.h`, PHY/NHM helpers from `phy.h`, power-save helpers from `ps.h`, SER flags and notification from `ser.h`, HCI callbacks from `rtwdev->hci.ops`, and chip-specific callbacks/tables from `rtwdev->chip`.

Linux kernel dependencies visible in the code include `read_poll_timeout*()`, `FIELD_GET/PREP`, `u32_encode_bits()`, `u32_replace_bits()`, `test_bit()/set_bit()/clear_bit()`, spinlocks, RCU, `sk_buff`, `ieee80211_*` mac80211 APIs, `cfg80211_*` APIs, `get_random_u32()`, and standard delay helpers such as `udelay()`, `fsleep()`, `msleep()`, and `mdelay()`.

## Integration Points

- Chip integration: `rtw89_mac_gen_ax` is consumed through `rtwdev->chip->mac_def`; many generic wrappers call these function pointers to abstract AX versus newer generations.
- Firmware integration: firmware download, readiness checks, H2C role/CAM/join/scan/offload/packet-drop commands, firmware message-register transactions, early H2Cs, and C2H completions are handled here or routed through `fw.h` helpers.
- HCI integration: PCIE/USB/SDIO differences influence power sequencing masks, DLE quota tables, HFC initial parameters, DMA pre-enable settings, path readiness timeouts, HCI pre/post init callbacks, and host release-report mode.
- mac80211/cfg80211 integration: VIF and station state are reflected into hardware ports and MAC IDs; scan C2Hs stop/wake queues and complete scans; beacon-loss/RSSI CQM notifications and station power-save transitions are reported upward.
- CAM/security integration: VIF creation/removal calls CAM initialization and firmware CAM H2Cs; security engine setup enables encryption/decryption, management frame decryption controls, and CAM table access.
- Bluetooth coexistence integration: LTE mailbox read/write helpers, PTA mode setup, grant programming, scoreboard updates, control-path switching, and packet-loss timer counters connect MAC control to coexistence logic.
- SER/debug integration: error status getters/setters, DMAC/CMAC dumps, IMR programming, quota-loss diagnostics, firmware state dumps, and SER notifications support recovery and postmortem analysis.
- WoW integration: WoW MAC configuration resizes RX quotas, toggles CPU-IO RX via firmware message registers, stops header RX, changes forwarding/reporting registers, and processes AOAC C2H reports.

## Risks

- Register sequencing is fragile. Many routines assume a specific order of clock/function enable, quota programming, polling, and IMR enablement; reordering can leave WDE/PLE, CMAC, or firmware-download paths stuck.
- Chip/HCI conditionals are dense. RTL8852A/B/C, RTL8851B, RTL8852BT, RTL8922A, AX versus BE, and PCIE/USB/SDIO paths often diverge; changes need coverage across combinations or they risk silent hardware regressions.
- Polling timeouts are operationally significant. LTE access, DLE DFI, power command polling, WDE/PLE ready bits, CPWM acknowledgement, ADDR CAM reset, firmware path readiness, XTAL SI, queue empty, and CPU-IO operations all fail through timeouts that may be intermittent on real hardware.
- Some paths intentionally tolerate unplugged devices by suppressing I/O warnings or skipping normal power-off work. New diagnostics or register access in those paths could reintroduce warnings during device removal.
- VIF/port logic uses RCU-protected bss configuration and port-specific register masks. Incorrect lifetime assumptions or port bounds can corrupt unrelated ports or use stale link configuration.
- C2H parsing depends on firmware ABI bit layouts and chip-generation feature flags. Misclassifying atomic handlers, event classes, scan versions, or TX report formats can cause missed completions, stuck waits, or bad TX status reporting.
- DBCC/band1 enable changes DLE quotas after stopping TX and pausing MAC IDs. Failure paths before restoring scheduler state or MACID pause/sleep registers could leave traffic blocked.
- Direct indirect-memory/table writes are skipped under secure boot for some tables. Any new direct table writes must respect secure-boot and chip-generation constraints.

## Test and Build Signals

- A basic build signal is successful compilation of the rtw89 driver with this file and the included local headers; this file references many chip/HCI/FW helpers and bit masks, so compiler errors are likely to catch missing prototypes, table fields, enum values, and firmware ABI structure mismatches.
- Runtime init logs are strong signals: failures usually print `[ERR]DLE pre init`, `[ERR]HCI FC init`, `[ERR]DMAC init`, `[ERR]CMAC init`, firmware readiness failures, or power sequencing poll timeouts.
- Hardware bring-up should exercise `rtw89_mac_preinit()`, `rtw89_mac_partial_init()`, `rtw89_mac_init()`, firmware download readiness, DLE/HFC ready polling, IMR enablement, and early H2C sending.
- VIF tests should cover station and AP mode add/update/remove, beacon interval/DTIM/BSS color programming, TSF reads/resync, AP beacon enable/disable, and beacon loss/RSSI C2H handling.
- Scan tests should cover offload scan leave/enter/end events, queue stop/wake behavior, 2.4/5/6 GHz band derivation, BE scan event versions, abort handling, and repeated channel-list continuation.
- Power tests should cover power on/off retry, USB probe with already-on MAC returning `-EAGAIN`, RPWM/CPWM low-power entry/exit acknowledgement, notify-wake, unplugged power-off, and WoW enable/disable transitions.
- Datapath tests should monitor TX queue flush behavior, scheduler stop/resume save/restore, packet drop by VIF/band, PPDU status enable/disable, TX report completion, TX time/retry limit programming, and RTS threshold updates.
- Coexistence and beamforming tests should cover PTA mode setup, LTE read/write timeouts, grant programming, scoreboard changes, control-path switching, BFee enable/disable, CSI parameter setup, GID table writes, and BF monitor tracking.
