# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.c

## Purpose

`hw.c` is the RTL8821AE/RTL8812AE PCI wireless hardware control implementation. It owns MAC power sequencing, firmware download coordination, descriptor/RQPN/LLT setup, EEPROM/efuse interpretation, interrupt masking, beacon and media-state register programming, rate-adaptation table updates, security CAM programming, RF-kill GPIO polling, Bluetooth coexistence handoff, WoWLAN setup/resume, and wake-pattern CAM writes.

The file is the main bridge between mac80211-facing driver operations and low-level RTL8821AE register/FW protocols. Most exported functions are declared in `hw.h` and are reached through the driver operation table in the surrounding `rtlwifi` subsystem.

## Important APIs/Data Structures

- `rtl8821ae_hw_init()` performs adapter bring-up, including ASPM disable/enable, MAC reset/power-on, firmware download, PHY MAC/BB/RF config, hardware defaults, security config, BT init, DMA release, and dynamic-management init.
- `rtl8821ae_card_disable()` performs normal power-off or WoWLAN suspend preparation depending on `HAL_DEF_WOWLAN`, station mode, and `rtlhal->enter_pnp_sleep`.
- `rtl8821ae_get_hw_reg()` and `rtl8821ae_set_hw_reg()` are generic hardware variable accessors for MAC address, BSSID, media status, slot/SIFS, RCR, RF state, firmware power-save state, RPWM, H2C power modes, join reports, AID, TSF correction, NAV upper bound, and keep-alive.
- `rtl8821ae_read_eeprom_info()` discovers chip version, RF paths, EEPROM-vs-efuse boot type, autoload status, and calls `_rtl8821ae_read_adapter_info()` to parse power tables, PA/LNA/RFE, channel plan, crystal cap, thermal meter, antenna diversity, BT coexistence, board type, LED open-drain state, and OEM ID.
- `rtl8821ae_update_hal_rate_tbl()` chooses between firmware RA mask H2C updates and direct ARFR table programming. Its helpers translate HT/VHT capabilities, channel width, RF type, wireless mode, RSSI level, short GI, and rate indexes into hardware masks.
- `rtl8821ae_set_key()` programs or clears hardware CAM entries using `rtl_cam_*()` helpers. It maps driver encryption enums to CAM cipher IDs and selects pairwise/group/default-key entry positions.
- `rtl8821ae_add_wowlan_pattern()` writes wake-frame CAM entries into the RX packet buffer debug access window using `struct rtl_wow_pattern` CRC, type, and mask fields.
- Central state comes from `struct rtl_priv`, `struct rtl_hal`, `struct rtl_pci`, `struct rtl_mac`, `struct rtl_ps_ctl`, `struct rtl_efuse`, `struct rtl_phy`, `struct ieee80211_hw`, and `struct ieee80211_sta`.
- Register access uses `rtl_read_byte/word/dword()`, `rtl_write_byte/word/dword()`, `rtl_set_bbreg()`, and many register/bit constants from `reg.h`, `def.h`, firmware headers, and shared `rtlwifi` headers.

## Control Flow

Bring-up starts in `rtl8821ae_hw_init()`. The function marks initialization in progress, checks whether WoWLAN remote wakeup is supported, disables ASPM, detects whether MAC is already powered, and handles wake-from-PnP paths through `_rtl8821ae_wowlan_initialize_adapter()`. It checks and resets PCIe DMA hangs, powers off any stale MAC state, initializes MAC via `_rtl8821ae_init_mac()`, downloads firmware, configures PHY MAC/BB/RF, applies 8812 1T special config when needed, configures MAC registers, resets CAM, enables hardware security, writes MAC address, enables ASPM backdoor and ASPM, initializes BT hardware, applies NAV upper limit, releases DMA, starts dynamic management, and initializes static MacID media status.

MAC initialization is split across `_rtl8821ae_init_mac()`, `_rtl8821ae_llt_table_init()`, `_rtl8821ae_hw_configure()`, and PCIe helpers. `_rtl8821ae_init_mac()` runs the chip-specific power sequence, enables CR/HW sequence controls, initializes LLT when MAC was off, clears interrupts, enables firmware beamformer interrupt, sets TRXDMA/RCR/RX filters, writes TX/RX descriptor DMA base addresses, and refreshes LED state. `_rtl8821ae_hw_configure()` then applies retry, ARFR, beacon, aggregation, NAV, and EDCA defaults.

Power-save control flows through `_rtl8821ae_fwlps_enter()`, `_rtl8821ae_fwlps_leave()`, `_rtl8821ae_set_fw_clock_on()`, `_rtl8821ae_set_fw_clock_off()`, and `HW_VAR_FW_LPS_ACTION`. These functions coordinate RPWM/CPWM state, firmware power mode H2C commands, low-power clock gating, pending TX queues, and timers under `fw_ps_lock`.

Beacon and media-state changes use `_rtl8821ae_set_media_status()`, `_rtl8821ae_stop_tx_beacon()`, `_rtl8821ae_resume_tx_beacon()`, `_rtl8821ae_set_bcn_ctrl_reg()`, `rtl8821ae_set_beacon_related_registers()`, and `rtl8821ae_set_beacon_interval()`. Station/no-link modes stop beacon TX and enable beacon-subfunction behavior; AP/adhoc modes resume beacon TX. BSSID filtering is toggled by `rtl8821ae_set_check_bssid()` by updating RCR bits and BCN control.

Interrupt handling is direct: `rtl8821ae_enable_interrupt()` optionally clears stale HISR/HISRE/HSISR status then writes HIMR/HIMRE/HSIMR masks from `rtlpci`; `rtl8821ae_disable_interrupt()` masks HIMR/HIMRE; `rtl8821ae_interrupt_recognized()` reads and acknowledges ISR and HISRE into `struct rtl_int`.

EEPROM parsing begins with chip version and autoload checks in `rtl8821ae_read_eeprom_info()`. `_rtl8821ae_read_adapter_info()` allocates a temporary `HWSET_MAX_SIZE` buffer, loads selected efuse fields through `rtl_get_hwinfo()`, parses per-band TX power arrays, derives PA/LNA/RFE and BT coexistence data differently for 8812AE and 8821AE, then stores board/channel/thermal/antenna/OEM details in `rtl_efuse` and `rtl_hal`.

WoWLAN suspend in `rtl8821ae_card_disable()` dynamically reserves TX packet buffer space for reserved pages, sends firmware global/reserved-page/media/wow/keepalive/disconnect commands, waits for RX DMA idle, resets TRX rings, configures PME/clock/reset registers, then enables remote wake control and stops PCIe TX DMA. Resume-side support in `_rtl8821ae_wowlan_initialize_adapter()` reads wake reason, handles DMA hang reset, restores descriptor addresses, disables WoWLAN firmware controls, reinitializes LLT/RQPN if needed, releases DMA, and reenables L1off/LTR.

## Dependencies

- Shared Realtek driver headers: `../wifi.h`, `../efuse.h`, `../base.h`, `../regd.h`, `../cam.h`, `../ps.h`, `../pci.h`, `../pwrseqcmd.h`, and `../btcoexist/rtl_btc.h`.
- RTL8821AE local headers: `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `led.h`, `hw.h`, and `pwrseq.h`.
- Linux/mac80211 and PCI concepts through `struct ieee80211_hw`, `struct ieee80211_sta`, `enum nl80211_iftype`, `struct pci_dev`, `pci_find_capability()`, config-space accessors, DMA unmapping, timers, spinlocks, `sk_buff` queues, and `ktime_get_real_seconds()`.
- Firmware command helpers such as `rtl8821ae_download_fw()`, `rtl8821ae_fill_h2c_cmd()`, `rtl8821ae_set_fw_*()`, and chip-specific reserved-page helpers.
- PHY/DM/CAM helpers including `rtl8821ae_phy_*()`, `rtl8821ae_dm_*()`, `rtl_cam_*()`, `rtl_mrate_idx_to_arfr_id()`, and BT coexistence callbacks.

## Integration Points

- The `hw.h` exported functions are intended for the RTL8821AE hardware ops table and related PCI/mac80211 callbacks.
- `rtl8821ae_get_hw_reg()` and `rtl8821ae_set_hw_reg()` are internal dispatch points used by other rtlwifi layers through `rtlpriv->cfg->ops`.
- Firmware integration is through H2C commands, RPWM/CPWM registers, reserved page download, WoWLAN command sequences, and firmware-ready state tracking in `rtl_hal`.
- PHY integration happens after firmware download through MAC/BB/RF config and band switching, plus ongoing rate-mask and channel-access updates.
- Security integration depends on shared CAM helpers and `rtlpriv->sec` key buffers/lengths populated by the mac80211 key path.
- Power management integrates with IPS/LPS state in `rtl_ps_ctl`, PCIe ASPM/LTR/L1off, RF-kill GPIO state, WoWLAN wake reasons, PME status, and TRX ring reset hooks.
- LED integration is via `rtlpriv->cfg->ops->led_control()` and direct calls to `rtl8821ae_sw_led_*()` or `rtl8812ae_sw_led_*()` while refreshing hardware state.

## Risks

- This file is register-sequence heavy. Small ordering changes around MAC reset, LLT/RQPN setup, DMA pause/release, reserved-page download, or firmware power-save transitions can hang PCIe DMA, break wakeup, or leave firmware and host state inconsistent.
- `rtl8821ae_set_hw_reg()` uses a `u8 *` payload with many implicit casts to `u16`, `u32`, `bool`, enums, and structures. Callers must pass correctly sized/aligned data for each `HW_VAR_*`.
- EEPROM parsing assumes fixed offsets and array dimensions for both 2.4 GHz and 5 GHz power data. Off-by-one or default-value mistakes can affect regulatory power behavior.
- Rate-mask construction combines multiple capability sources and chip/RF-type decisions. Incorrect masks can silently reduce throughput or advertise unsupported rates to firmware.
- WoWLAN paths depend on `enter_pnp_sleep`, link mode, firmware state, dynamic RQPN resizing, reserved page validity, and DMA idle polling. Failure paths mostly log and continue, so behavioral regressions may appear only in suspend/resume testing.
- `rtl8821ae_set_key()` depends on `rtlpriv->sec.key_len` and `key_buf` already being populated. CAM entry selection differs for AP, adhoc, WEP/default keys, group keys, and pairwise keys.
- Some debug output uses `printk()` in WoWLAN flow, which can be noisy compared with the rest of the file's `rtl_dbg()` pattern.
- Empty `rtl8821ae_suspend()` and `rtl8821ae_resume()` mean suspend/resume behavior is likely handled elsewhere; changing assumptions here requires checking integration code outside this file.

## Test/Build Signals

- Build coverage should include this driver object with warnings enabled; the file exercises many implicit casts, chip-specific constants, and conditional firmware/WoWLAN code paths.
- Initialization testing should verify firmware download success, MAC/BB/RF config success, interrupt enable/disable behavior, DMA descriptor base programming, and that `rtl8821ae_hw_init()` returns nonzero on MAC or firmware failure.
- Runtime smoke signals include successful association in station mode, AP/adhoc beacon operation, BSSID filtering during link and scan transitions, stable RX/TX after DMA hang checks, and LED state changes across power/link events.
- Security testing should cover WEP, TKIP, CCMP, group and pairwise keys, AP CAM allocation, adhoc behavior, and clear-all CAM reset.
- Power testing should cover IPS/LPS enter/leave, RF-kill GPIO transitions, normal card disable, WoWLAN suspend/resume with wake reasons, reserved-page download, and PCIe DMA release after resume.
- Rate testing should cover 2.4 GHz/5 GHz, HT/VHT, 20/40/80 MHz, 1T1R and 2T2R variants, RSSI-level changes, short GI, and firmware RA-mask mode versus direct ARFR programming.
