# Research: sources/linux/drivers/net/wireless/realtek/rtw89/core.h

## Purpose

`core.h` is the central public contract for the Realtek `rtw89` wireless driver core. It defines the common device model, chip and bus abstraction tables, firmware state, regulatory and transmit-power data, receive/transmit descriptor formats, per-VIF and per-station link state, Bluetooth coexistence records, wake-on-wireless state, and the public core function prototypes used by implementation units.

The header is not just declarations for one subsystem. It is the shared schema that lets mac80211-facing code, HCI-specific code, chip-specific code, firmware command paths, RF calibration, regulatory power handling, scanning, MLO/DBCC, power save, NAPI, and SER recovery exchange state through `struct rtw89_dev` and its nested records.

## Important APIs and Data Structures

The primary object is `struct rtw89_dev`. It owns mac80211 and device pointers, capability pointers (`chip`, `variant`, `pci_info`, `rfe_parms`), runtime state (`hal`, `mac`, `fw`, `hci`, `efuse`, `regulatory`, `sar`, `tas`, `btc`, `wow`), lists and work items, bitmaps for ports/MAC IDs/flags/quirks/offloaded packets, RF calibration state, PHY statistics, NAPI state, and a trailing `priv[]` area for HCI-private bus data.

`struct rtw89_chip_info` describes a supported chip generation and capability set. It includes chip ID and generation, `struct rtw89_chip_ops`, MAC/PHY generation definitions, firmware naming requirements, FIFO/DLE/HFC settings, supported bands and bandwidths, security CAM limits, efuse sizes, power sequences, PHY/RF tables, RFE transmit-power tables, coexistence constants, H2C/C2H register layout, interrupt-mask tables, EDCCA/rfkill/xtal definitions, WoWLAN support, and default quirks.

`struct rtw89_hci_ops` abstracts the host bus. Its callbacks cover TX write/kick, queue flush, reset/start/stop/pause, low-power switching, register read/write, PCI config access, MAC pre/post init/deinit, TX resource reclaim, NAPI polling, recovery, interrupt control, TXDMA/TRXHCI control, DMA idle polling, index clearing, BDRAM reset, and HCI cleanup. `struct rtw89_hci_info` stores the selected ops, HCI type, DLE type, RPWM/CPWM registers, pause state, and TX report enablement.

`struct rtw89_chip_ops` abstracts chip-family behavior. It covers BB/RF enablement, PHY init/reset, RF register access, channel setting, efuse/phycap reading, FEM/RFE/RFK hooks, transmit power setup, thermal query, channel-to-RF conversion, PPDU/RSSI parsing, BTG/NBTG controls, TX/RX path setup, power functions, descriptor parsing/filling, DMA channel mapping per HCI type, MAC grant/control path, scheduler stop/resume, H2C table updates, beacon updates, BA CAM updates, WoW CAM updates, and Bluetooth coexistence controls.

The TX/RX wire formats are represented by packed descriptor bodies: `rtw89_txwd_body`, `rtw89_txwd_body_v1`, `rtw89_txwd_body_v2`, `rtw89_txwd_info`, `rtw89_txwd_info_v2`, short and long RX descriptors up to v3, and `rtw89_rxdesc_phy_rpt_v2`. Parsed software views are `struct rtw89_tx_desc_info`, `struct rtw89_rx_desc_info`, `struct rtw89_rx_phy_ppdu`, and `struct rtw89_core_tx_request`.

Per-interface and per-station state is split between mac80211 private storage containers and link instances. `struct rtw89_vif` tracks the driver VIF, scan/ROC state, traffic stats, MLO transition state, link instance pool, and active link pointers. `struct rtw89_vif_link` stores link-specific MAC ID, port, addresses, PHY/MAC index, role, 6 GHz power/TPE, beacon/P2P/MCC state, CAM entries, TX queue parameters, and rate pattern. `struct rtw89_sta` tracks station-wide flags, ROC queue, AMPDU/TID stats, security CAM bitmap, and station link instances. `struct rtw89_sta_link` stores link-specific MAC ID, retry/rate adaptation state, RSSI/SNR/EVM EWMA values, RX status, HTC template, CAM entries, BA CAM list, and TX control limits.

Security and address matching are modeled with CAM records: `rtw89_cam_info`, `rtw89_addr_cam_entry`, `rtw89_bssid_cam_entry`, `rtw89_sec_cam_entry`, and `rtw89_ba_cam_entry`. Bitmaps and bounded arrays define maximum address, BSSID, security, and BA CAM slots.

Firmware state is represented by `rtw89_fw_info`, `rtw89_fw_suit`, `rtw89_fw_log`, `rtw89_fw_elm_info`, and `rtw89_fw_secure`. Firmware features are bit-indexed by `enum rtw89_fw_feature` and manipulated through `RTW89_CHK_FW_FEATURE`, `RTW89_CHK_FW_FEATURE_GROUP`, `RTW89_SET_FW_FEATURE`, and `RTW89_CLR_FW_FEATURE`. Version macros normalize firmware, multi-firmware, and header version fields into comparable integer codes.

Regulatory, SAR, antenna gain, and transmit power are modeled through `rtw89_regulatory_info`, `rtw89_regd`, `rtw89_regd_data`, `rtw89_sar_info`, ACPI SAR tables, `rtw89_ant_gain_info`, `rtw89_6ghz_span`, RFE transmit-power rule tables, and many band/rate/channel enums. These structures encode 2.4 GHz, 5 GHz, and 6 GHz channel counts, regulatory domains, 6 GHz power classes, transmit power by rate, beamforming state, bandwidth, RU, NSS, and OFDMA dimensions.

The header also defines large Bluetooth coexistence state and report structures under the `rtw89_btc_*` prefix. These include Wi-Fi and Bluetooth role/profile descriptors, firmware report control versions, TDMA slots, coexistence policy state, counters, antenna/module info, RF parameters, report buffers, and the top-level `struct rtw89_btc` embedded in `rtw89_dev`.

Key inline API groups include HCI dispatchers (`rtw89_hci_tx_write`, `rtw89_hci_start`, `rtw89_hci_reset`, register accessors), chip dispatchers (`rtw89_chip_*` wrappers), mac80211 private-data converters (`vif_to_rtwvif`, `rtwvif_to_vif`, `sta_to_rtwsta`, `rtwsta_to_sta`), link lookup helpers, RCU association helpers, register bit/mask helpers, firmware suit selection, RX SKB allocation, TX wait completion, MLO/DBCC active PHY helpers, and throughput conversion.

## Control Flow

The header describes a layered dispatch flow. Public core functions such as `rtw89_core_init`, `rtw89_core_register`, `rtw89_core_start`, `rtw89_core_tx_write`, `rtw89_core_rx`, `rtw89_set_channel`, scan handlers, ROC handlers, station link handlers, and regulatory setup are declared here. Their implementations are not in this file, but their signatures show that most flows operate on `struct rtw89_dev` and then fan out through HCI and chip operation tables.

Transmit flow is represented as: mac80211/core code builds an `rtw89_core_tx_request` with an SKB, VIF/STA/link pointers, TX type, descriptor info, and optional wait state; chip-specific descriptor filling is reached through `rtw89_chip_fill_txdesc` or firmware-command variants; bus-specific submission goes through `rtw89_hci_tx_write`; DMA channel selection goes through `rtw89_chip_get_ch_dma`; kick-off goes through `rtw89_hci_tx_kick_off` or public `rtw89_core_tx_kick_off`. TX completion can update `rtw89_tx_wait_info` through `rtw89_core_tx_wait_complete`, and reset paths are required to complete pending TX wait SKBs before `rtw89_tx_wait_list_clear` reclaims completed wait records.

Receive flow is represented as: HCI/NAPI supplies RX data to core RX routines; chip-specific RX descriptor parsing is dispatched by `rtw89_chip_query_rxdesc`; parsed state lands in `rtw89_rx_desc_info`; PHY reports are modeled by `rtw89_rx_phy_ppdu`; RSSI/PPDU conversion is chip-specific through `query_ppdu`, `convert_rpl_to_rssi`, and `phy_rpt_to_rssi`; final RX status uses mac80211 structures such as `ieee80211_rx_status`. Monitor mode changes allocation by reserving radiotap headroom in `rtw89_alloc_skb_for_rx`.

Initialization and power flow is split between core, chip, and HCI. Core allocation and registration use `rtw89_alloc_ieee80211_hw`, `rtw89_core_init`, and `rtw89_core_register`. HCI startup/shutdown uses `rtw89_hci_start`, `rtw89_hci_stop`, `rtw89_hci_deinit`, and callback slots for MAC pre/post init. Chip setup uses power-on/off functions, BB/RF enablement, PHY table configuration, efuse/phycap reading, RFE parameter setup, and transmit-power unit initialization.

Channel, RF, and calibration flow is driven by `rtw89_chan`, `rtw89_chanctx`, `rtw89_channel_help_params`, `rtw89_set_channel`, and chip hooks such as `set_channel`, `set_channel_help`, `rfk_channel`, `rfk_band_changed`, `rfk_scan`, and `rfk_track`. DBCC/MLO affects which PHY contexts are active through `rtw89_get_active_phy_bitmap`, `rtw89_for_each_active_bb`, and `rtw89_for_each_capab_bb`.

Interface and station flow is link-aware. `rtw89_init_vif` and `rtw89_init_sta` establish base objects; `rtw89_vif_set_link`, `rtw89_sta_set_link`, unset helpers, and iteration macros manage MLO link arrays. Association maps a MAC ID to an RCU-protected `rtw89_sta_link` using `rtw89_assoc_link_set`; disassociation clears that pointer and waits for RCU readers. Helpers dereference current BSS/link-station state with fallback behavior and optional error logging if an exact link object is missing.

Firmware command and event flow is reflected by H2C/C2H counters in `rtw89_fw_info`, firmware suit selection by type, wait-condition infrastructure in `rtw89_wait_info`, and public functions for H2C TX, wait preparation/evaluation, and condition completion. Several subsystems embed their own wait state, including firmware offload, power save, WoWLAN, MCC, and MLO.

## Dependencies

This header depends directly on Linux kernel and mac80211/cfg80211 types through `<linux/average.h>`, `<linux/bitfield.h>`, `<linux/dmi.h>`, `<linux/firmware.h>`, `<linux/iopoll.h>`, `<linux/workqueue.h>`, and `<net/mac80211.h>`.

Kernel infrastructure dependencies visible in the declarations include `sk_buff`, `napi_struct`, `net_device`, workqueues, `wiphy_work`, delayed work, completions, atomics, spinlocks, list heads, RCU, bitmaps, refcounts, firmware blobs, DMI system IDs, endianness types, `__packed`, `__counted_by`, and helper macros such as `BIT`, `GENMASK`, `FIELD_GET`-style bit helpers, `container_of`, and EWMA declarations.

mac80211/cfg80211 dependencies include `ieee80211_hw`, `ieee80211_ops`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_bss_conf`, `ieee80211_link_sta`, TX queues, RX status, rate information, channel definitions, scan and scheduled-scan requests, key configuration, AMPDU parameters, P2P NoA descriptors, TID config, WoWLAN support, and nl80211 band/channel-width/RU enums.

The header has forward declarations for driver-local structures defined elsewhere, including PCI and USB bus info, MAC/PHY generation definitions, firmware blacklist and element headers, efuse block configuration, RF/TSSI/txpower tracking types, debugfs, regulatory data, and WoW CAM info. Because only this file was researched, those dependencies are identified only by name and role implied by fields or signatures.

## Integration Points

The mac80211 integration point is `extern const struct ieee80211_ops rtw89_ops`, plus the driver-private storage conversions that treat `ieee80211_vif::drv_priv`, `ieee80211_sta::drv_priv`, and `ieee80211_txq::drv_priv` as `rtw89_vif`, `rtw89_sta`, and `rtw89_txq`. Public prototypes expose lifecycle, TX/RX, NAPI, station, VIF, scan, ROC, beacon, TID, rfkill, registration, and channel operations to the rest of the driver.

The bus integration point is `struct rtw89_hci_ops`. PCI, USB, and SDIO are represented by `enum rtw89_hci_type` and `enum rtw89_hci_dle_type`; the HCI ops table hides bus-specific register access, DMA submission, interrupt handling, recovery, queue management, and low-power mode details from the core.

The chip integration point is `struct rtw89_chip_info` plus `struct rtw89_chip_ops`. Chip families plug in capability constants, register/table layouts, firmware definitions, RF/BB/txpower tables, and behavior callbacks while core code uses common wrappers. Several wrappers tolerate optional chip hooks, while descriptor and scheduler hooks are expected to be present.

The firmware integration point is firmware suit metadata, feature bitmaps, H2C/C2H counters, command wait infrastructure, and H2C callbacks in `rtw89_chip_ops`. Firmware feature groups allow the core to choose behavior based on versioned firmware capabilities without hard-coding only one firmware ABI.

The regulatory and power integration points are `rtw89_regd_setup`, `rtw89_regd_init_hint`, `rtw89_regd_get`, SAR/ACPI SAR state, antenna-gain state, 6 GHz TPE/span records, RFE transmit-power tables, and chip hooks for setting transmit power and UL TB offsets.

Bluetooth coexistence integrates through the embedded `struct rtw89_btc`, BTC HMSG events, coexistence work items, BTC state/report structures, and chip BTC callbacks. The coexistence records are versioned in multiple places, indicating that firmware/chip revisions can change report layout and control payloads.

Recovery and power-management integration appears through SER structures, HCI recovery callbacks, power flags, low-power/idle power-save state, RPWM/CPWM fields, LPS parameters, wake-on-wireless state, and work items used for tracking, channel context updates, coexistence, CFO, MCC, and antenna diversity.

## Risks

Many structures are ABI-like or hardware-layout-sensitive. Packed descriptors, firmware report structures, H2C/C2H records, CAM entries, and versioned BTC layouts depend on exact field sizes, ordering, endianness, and bitfield expectations. Compiler changes that alter packing, bitfield layout assumptions, flexible-array handling, or counted-by handling could break hardware or firmware communication.

The header relies heavily on function-pointer dispatch. Some wrappers directly call callbacks with no null check, while others treat callbacks as optional. Incorrect chip/HCI ops initialization can therefore fail at runtime in paths that the type system cannot prove safe.

Several inline helpers perform read-modify-write register updates. These helpers assume the relevant register accessors are valid and that masks are nonzero; `__ffs(mask)` on a zero mask would be invalid. `rtw89_write32_mask` warns on unaligned 32-bit register addresses, but the 8- and 16-bit helpers still depend on callers supplying meaningful masks.

RCU and lock expectations are part of the contract. RF register helpers assert the wiphy lock, association-link lookup uses RCU, TX wait records are freed with `kfree_rcu`, and `rtw89_tx_wait_list_clear` asserts the wiphy lock. Misusing these helpers outside expected lock/RCU regions can create races or use-after-free bugs.

Flexible-array and link-instance patterns require careful allocation sizing. `struct rtw89_dev` has trailing HCI-private storage, while `rtw89_vif` and `rtw89_sta` have counted flexible arrays for link instances. Helpers assume `links_inst_valid_num` and instance bitmaps are consistent with the allocation.

The MLO/DBCC logic creates several mode-dependent branches for active PHY selection, channel contexts, link arrays, and per-link BSS/STA dereferencing. A mismatch between `dbcc_en`, `mlo_dbcc_mode`, link IDs, channel-context assignments, and mac80211 link arrays can silently route work to the wrong PHY or fall back to a non-link BSS configuration.

Transmit-power and regulatory arrays are high-dimensional and indexed by band, bandwidth, NSS, NTX, rate section, beamforming, regulatory domain, 6 GHz power class, RU, and channel. Index-order comments explicitly warn against changing some enum orders; enum churn can corrupt table interpretation even if compilation still succeeds.

The BTC portion contains many versioned structures with similar names and differing field layouts. This is error-prone for parser/generator work because choosing the wrong version can still produce structurally valid C while exchanging the wrong binary record with firmware.

## Test and Build Signals

This file is a header, so direct unit behavior is limited. Build signals should include compiling all translation units that include `core.h`, with emphasis on warnings for packed structures, flexible arrays, bitfields, enum conversions, RCU annotations, lockdep assertions, and missing function-pointer initializers in chip/HCI tables.

Descriptor and firmware-facing changes should be validated with compile-time layout checks where available in implementation files, plus runtime smoke tests that exercise TX descriptor fill, RX descriptor parse, firmware download/H2C/C2H, and WoWLAN/MCC/MLO wait paths. The header itself exposes no static assertions for descriptor sizes, so regressions may only surface through integration builds or hardware tests.

Core lifecycle build coverage should include allocation/free, init/deinit, register/unregister, start/stop, NAPI init/start/stop/deinit, HCI start/stop/reset/deinit, and chip setup. These are declared here as public APIs and are the likely first compile/link indicators if a structural change breaks the driver.

Data-path test signals should cover TX with and without wait completion, TX reset cleanup, RX SKB allocation in monitor and non-monitor modes, RX descriptor versions, PPDU/RSSI conversion, BA CAM acquisition/release, and TID stats. These paths exercise the descriptor structures, SKB private data, CAM records, and inline dispatchers.

Configuration-path signals should cover channel changes across 2.4/5/6 GHz, 20/40/80/160/320 MHz widths, DBCC and MLO modes, regulatory country changes, 6 GHz power/TPE recalculation, SAR/ACPI SAR selection, antenna gain, TAS state, scan start/complete, ROC start/end, beacon updates, and P2P power-save NoA handling.

Because this header makes heavy use of Linux kernel APIs, a normal userspace compiler pass is not a meaningful validation target. The useful build signal is a kernel or kernel-subtree build configured with the relevant `rtw89` driver options and at least one supported bus backend, followed by hardware or simulator coverage for firmware, HCI, RF calibration, coexistence, and mac80211 operations.
