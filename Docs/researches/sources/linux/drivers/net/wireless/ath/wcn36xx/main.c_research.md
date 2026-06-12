# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/main.c

## Purpose

`main.c` is the main mac80211 and platform-driver integration point for the WCN36xx wireless driver. It declares supported channels/rates/capabilities, registers `ieee80211_ops`, manages device probe/remove, maps platform resources, starts and stops firmware/DXE subsystems, and translates mac80211 callbacks into SMD/HAL operations.

## Important APIs/Data Structures

- Module parameter `debug_mask` controls `wcn36xx_dbg_mask`.
- Channel/rate tables: `wcn_2ghz_channels`, `wcn_5ghz_channels`, `wcn_2ghz_rates`, `wcn_5ghz_rates`, `wcn_band_2ghz`, and `wcn_band_5ghz`.
- Power-management support: `wowlan_support`, `wcn36xx_suspend()`, `wcn36xx_resume()`, and `wcn36xx_set_rekey_data()` under `CONFIG_PM`.
- Core mac80211 callbacks include `wcn36xx_start()`, `wcn36xx_stop()`, `wcn36xx_config()`, `wcn36xx_tx()`, `wcn36xx_set_key()`, `wcn36xx_hw_scan()`, `wcn36xx_cancel_hw_scan()`, software scan hooks, `wcn36xx_bss_info_changed()`, interface and station add/remove, `wcn36xx_ampdu_action()`, `wcn36xx_flush()`, `wcn36xx_get_survey()`, and `wcn36xx_sta_statistics()`.
- `wcn36xx_ops` binds the callback table to mac80211.
- `wcn36xx_init_ieee80211()` initializes hw/wiphy feature flags, interface modes, bands, cipher suites, queue counts, private data sizes, and extended features.
- `wcn36xx_platform_get_resources()` resolves IRQs, Qualcomm shared-memory state handles, Pronto/Riva MMIO nodes, DXE/CCU mappings, and Iris RF ID.
- `wcn36xx_probe()` allocates/registers the `ieee80211_hw` instance and opens the WCNSS SMD/RPMSG channel. `wcn36xx_remove()` unregisters and releases resources.

## Control Flow

Probe allocates `ieee80211_hw`, initializes mutexes/queues/buffers, sets a 32-bit DMA mask, reads the NV firmware-name property, opens the `WLAN_CTRL` SMD channel, optionally applies `local-mac-address`, maps resources, initializes mac80211 capabilities, and registers the hardware.

Mac80211 start opens the SMD channel, allocates DXE memory pools and control blocks, loads NV, starts firmware, performs feature-cap exchange on newer firmware, initializes DXE, initializes debugfs, initializes the VIF list and locks, and returns ready. Failure unwinds in reverse through DXE/SMD cleanup labels. Stop aborts any active scan, removes debugfs, stops SMD, deinitializes DXE, closes SMD, and frees DXE memory/control blocks.

Runtime callbacks mostly lock `conf_mutex` and translate mac80211 state changes into SMD requests. Channel config either manages software-scan scan sessions or switches operating channel. Power-save config enters/exits BMPS for known VIFs. BSS changes drive join/config/delete BSS, link-state transitions, association setup, beacon/probe template updates, and keep-alive enablement. Key setup maps Linux ciphers to HAL encryption types, reorders TKIP MIC material for firmware, and installs/removes BSS or station keys. Scan handling uses firmware scan offload when the capability and channel count allow it, otherwise asks mac80211 to fall back to software scan.

Remove unregisters mac80211, releases firmware, shared-memory state handles, SMD endpoint, MMIO mappings, queued AMSDUs, mutexes, and the hw allocation.

## Dependencies

- Linux subsystems: module/platform driver, firmware loader, device tree, OF address mapping, rpmsg, Qualcomm SMEM state, WCNSS control, mac80211/cfg80211, IPv6 neighbor/address tracking, DMA, SKB queues, and netdevice multicast lists.
- Internal headers: `wcn36xx.h`, `testmode.h`, and `firmware.h`.
- Internal modules reached through function calls include SMD control path, DXE DMA path, PMC power management, debugfs, testmode, TX/RX helpers, and firmware capability helpers.
- HAL enums/constants from `hal.h` are used through internal includes for rates, link states, scan modes, encryption, stats, and config IDs.

## Integration Points

- Exposes the driver to device tree via compatible string `"qcom,wcnss-wlan"` and registers as platform driver `"wcn36xx"`.
- Registers with mac80211 through `ieee80211_register_hw()` and `wcn36xx_ops`.
- Uses `qcom_wcnss_open_channel()` to communicate with firmware over `WLAN_CTRL`.
- Maps CCU and DXE MMIO regions referenced by lower-level DXE code.
- Integrates firmware feature capabilities through `wcn->fw_feat_caps`, especially scan offload and debug capability printing.
- Bridges mac80211 station/VIF private data to firmware indices, encryption state, supported rates, and offload state.

## Risks

- Startup and shutdown ordering is delicate: SMD, NV load, feature exchange, DXE allocation, and debugfs must be unwound correctly on each failure path.
- `wcn36xx_hw_scan()` returns `1` to request software scan fallback; callers and future edits must preserve that mac80211 convention.
- Several SMD calls ignore return values in runtime paths, so firmware command failures may leave host and firmware state diverged.
- Key handling assumes `sta_priv` exists for pairwise keys and manually reorders TKIP key bytes; malformed assumptions can break encryption.
- `wcn36xx_change_opchannel()` breaks the band loop when it encounters a null band, which assumes bands are populated densely from index zero.
- Suspend disables IRQs after firmware offload commands; error paths before IRQ disable and resume ordering require careful testing.
- Device-tree resource names and RF ID detection are required for correct MMIO mapping and band/VHT capability exposure.

## Test/Build Signals

- Build signals: driver compiles with and without `CONFIG_PM`, `CONFIG_IPV6`, and testmode support; callback signatures match the kernel mac80211 API.
- Probe signals: successful platform probe, SMD endpoint creation, resource mapping, `ieee80211_register_hw()`, and correct MAC address assignment.
- Runtime signals: start/stop without leaks, scan offload and software scan fallback, association/disassociation, AP beaconing, key install/remove for supported ciphers, TX/RX traffic, AMPDU setup/teardown, multicast filter updates, survey/stat retrieval, suspend/resume with WOW/GTK offload, and module remove.
