# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/core.c

## Purpose
`core.c` is the mac80211-facing rtlwifi core. It exports shared helpers for 5 GHz channel tables, firmware callbacks, register-delay command handling, beacon updates, command packet submission, LED defaults, Bluetooth-coexistence defaults, and DIG initialization. Its main product is `rtl_ops`, the `struct ieee80211_ops` callback table used by transport drivers such as PCI.

## Important APIs/Data Structures
- `rtl_ops` wires mac80211 operations to rtlwifi callbacks for start/stop, tx, interface changes, config, filters, keys, EDCA, BSS changes, TSF, AMPDU, scan, rfkill, station add/remove, flush, and TIM updates.
- `channel5g` and `channel5g_80m` are exported channel-center helper tables.
- `rtl_fw_cb()` and `rtl_wowlan_fw_cb()` copy requested firmware into `rtlhal.pfirmware` or `rtlhal.wowlan_firmware`.
- `rtl_hal_pwrseqcmdparsing()` interprets `struct wlan_pwr_cfg` power-sequence commands from `pwrseqcmd.h`.
- `rtl_cmd_send_packet()` submits a command frame through the PCI beacon queue path.
- `rtl_dm_diginit()` initializes `struct dig_t` thresholds and state.

## Control Flow
Adapter bring-up enters through `rtl_op_start()`, checks HAL/interface-start state, locks `conf_mutex`, calls `intf_ops->adapter_start()`, and kicks the watchdog. Stop flows through `rtl_op_stop()`, optionally preserves link state for WoWLAN sleep, clears security/link state, deinitializes deferred work, and calls `intf_ops->adapter_stop()`.

Transmit uses `rtl_op_tx()`: it rejects packets if HAL is stopped, RF is off, or the interface has not started; otherwise it lets the transport queue early-mode frames via `waitq_insert()` or sends through `adapter_tx()`.

Interface setup is handled by `rtl_op_add_interface()`, which supports station, P2P client/GO, AP, adhoc, and mesh by configuring beacon state, basic rates, retry limits, network type, MAC address, and P2P role. Removal clears beacon interrupts, link state, BSSID, vendor, opmode, and network type.

Configuration updates handle idle IPS, mac80211 PS requests, channel/bandwidth selection including 80 MHz center-channel math, receive filter flags, EDCA queue parameters, BSS association/disassociation, HT/VHT state, beacons, scan entry/exit, rfkill polling, key programming, and AMPDU session transitions. Suspend/resume under `CONFIG_PM` adds WoWLAN pattern programming, stop/start sequencing, and wakeup state management.

## Dependencies
This file depends heavily on `wifi.h` types and macros, `cam.h` security helpers, `base.h` core lifecycle helpers, `ps.h` IPS/LPS routines, `pwrseqcmd.h`, Bluetooth coexistence hooks, firmware loading APIs, cfg80211/mac80211 types, and hardware-specific `rtlpriv->cfg->ops` plus transport-specific `rtlpriv->intf_ops`.

## Integration Points
- Transport drivers provide `rtlpriv->intf_ops`; PCI supplies `rtl_pci_ops`.
- Hardware-family drivers provide `rtlpriv->cfg->ops` for register programming, channel switching, key/CAM operations, scan backup, power state, interrupts, and rate tables.
- mac80211 calls into `rtl_ops`; cfg80211 supplies WoWLAN and regulatory/channel structures.
- Bluetooth coexistence is notified for media, scan, IPS/LPS, and Wi-Fi-only paths.

## Risks
- Many callbacks assume `cfg->ops` functions are present and correctly matched to the hardware family.
- Channel-width and 80 MHz primary/center calculations can misprogram bandwidth if mac80211 chandef data or channel tables are inconsistent.
- Key handling mixes hardware and software crypto flags; unsupported ciphers or IBSS group keys deliberately fall back to software.
- WoWLAN pattern conversion shifts OS Ethernet masks into hardware LLC-relative masks; off-by-one or length mistakes would break wake filters.
- `rtl_cmd_send_packet()` directly uses PCI structures and the beacon queue, so it is not transport-generic despite living in core code.

## Test/Build Signals
- Build requires the containing rtlwifi objects and the kernel mac80211/cfg80211 APIs used by `rtl_ops`.
- Useful runtime signals include successful firmware callback completion, `ieee80211_register_hw()` later using `rtl_ops`, association/disassociation logs, scan notifications, and no WARNs from beacon update without a vif.
- WoWLAN paths require `CONFIG_PM`; debug output depends on `CONFIG_RTLWIFI_DEBUG`.
