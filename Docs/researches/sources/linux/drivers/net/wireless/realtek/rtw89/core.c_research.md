# Research: sources/linux/drivers/net/wireless/realtek/rtw89/core.c

## Purpose

`core.c` is the central implementation file for the Realtek `rtw89` mac80211 driver core. It binds chip-specific operations, firmware/HCI services, channel management, TX/RX descriptor handling, station and virtual-interface lifecycle, periodic dynamic-management work, coexistence notifications, power-save policy, RF-kill polling, MLO support, and mac80211 hardware registration.

The file does not implement every subsystem directly; instead it coordinates subsystems from included driver modules (`cam`, `chan`, `coex`, `efuse`, `fw`, `mac`, `phy`, `ps`, `sar`, `ser`, `txrx`, `wow`) and exposes exported symbols used by bus or chip-specific parts of the driver.

## Important APIs and Data Structures

- Module parameter:
  - `disable_ps_mode` controls `rtw89_disable_ps_mode`, disabling low-power mode selection.
- Static mac80211 capability tables:
  - `rtw89_channels_2ghz`, `rtw89_channels_5ghz`, `rtw89_channels_6ghz`.
  - `rtw89_bitrates`.
  - `rtw89_iface_limits`, `rtw89_iface_limits_mcc`, and `rtw89_iface_combs`.
  - `rtw89_iftypes_ext_capa` for station extended capabilities and MLO-related capability fields.
  - `rtw89_overlapping_6ghz` for 6 GHz SAR/ACPI/antenna-gain subband spans.
- Channel and rate helpers:
  - `rtw89_get_6ghz_span()`, `rtw89_legacy_rate_to_bitrate()`, `rtw89_get_default_chandef()`, and `rtw89_get_channel_params()`.
  - `rtw89_core_set_chip_txpwr()`, `rtw89_chip_rfk_channel()`, and `rtw89_set_channel()`.
- TX APIs:
  - `rtw89_core_tx_write()`, `rtw89_h2c_tx()`, `rtw89_core_tx_kick_off()`, and `rtw89_core_tx_kick_off_and_wait()`.
  - Queue/DMA mapping exports `rtw89_core_get_ch_dma()`, `_v1()`, and `_v2()`.
  - Descriptor fill exports `rtw89_core_fill_txdesc()`, `_v1()`, `_v2()`, `_v3()`, and firmware-command variants.
- RX APIs:
  - Descriptor parsers `rtw89_core_query_rxdesc()`, `_v2()`, and `_v3()`.
  - Main receive entry `rtw89_core_rx()`.
  - NAPI lifecycle `rtw89_core_napi_init()`, `rtw89_core_napi_start()`, `rtw89_core_napi_stop()`, and `rtw89_core_napi_deinit()`.
  - TID RX stats controls `rtw89_core_tid_rx_stats_ctrl()` and `rtw89_core_tid_rx_stats_reset()`.
- Work and tracking:
  - BA aggregation work, TXQ work, remain-on-channel work, traffic tracking, power-save tracking, beacon tracking, RFK tracking, and MLO tracking.
  - Wait/condition helpers `rtw89_wait_for_cond_prep()`, `rtw89_wait_for_cond_eval()`, and `rtw89_complete_cond()`.
- Station/vif lifecycle:
  - `rtw89_init_vif()`, `rtw89_init_sta()`, `rtw89_vif_set_link()`, `rtw89_vif_unset_link()`, `rtw89_sta_set_link()`, `rtw89_sta_unset_link()`.
  - `rtw89_core_sta_link_add()`, `rtw89_core_sta_link_assoc()`, `rtw89_core_sta_link_disassoc()`, `rtw89_core_sta_link_disconnect()`, and `rtw89_core_sta_link_remove()`.
  - MAC ID and BA CAM allocation helpers.
- Device lifecycle:
  - `rtw89_core_init()`, `rtw89_core_deinit()`, `rtw89_chip_info_setup()`, `rtw89_core_start()`, `rtw89_core_stop()`, `rtw89_core_register()`, `rtw89_core_unregister()`, `rtw89_alloc_ieee80211_hw()`, and `rtw89_free_ieee80211_hw()`.

## Control Flow

### Initialization and Registration

`rtw89_alloc_ieee80211_hw()` performs early firmware feature recognition, duplicates/modifies `rtw89_ops` when channel contexts are unavailable, decides whether MLO can be supported, allocates `ieee80211_hw`, and attaches the driver-private `struct rtw89_dev`.

`rtw89_core_init()` initializes lists, work items, delayed wiphy works, locks, wait objects, C2H queues, PPDU queues, traffic stats, default RX filter, DBCC/MLO defaults, BTC packet notification works, firmware completion objects, and subsystem state. It schedules firmware loading, then initializes SER, entity, SAR, and antenna-gain state.

`rtw89_chip_info_setup()` powers the MAC on, waits for firmware, recognizes firmware and elements, parses efuse/phycap maps, sets board/RFE/PHY parameters, chooses power-save mode, logs chip identity, and powers the MAC off.

`rtw89_core_register()` calls hardware registration, then initializes PHY DM data and debugfs. `rtw89_core_register_hw()` fills mac80211 `hw` and `wiphy` capabilities, supported bands, regulatory setup, SAR, interface combinations, feature flags, scan limits, WoWLAN hooks, MLO flags, and RF-kill polling before registering with mac80211.

### Start and Stop

`rtw89_core_start()` performs MAC and PHY preinitialization, MAC init, BTC power-on/init notifications, BB/RF reset and register init, PHY DM init, EDCCA/PPDU/PHY report setup, HCI start, periodic tracking work scheduling, late RFK init, BTC radio-on notification, firmware log configuration, BA CAM init, and TAS timer enablement.

`rtw89_core_stop()` is guarded by `RTW89_FLAG_RUNNING`. It disables TAS, notifies BTC radio-off and power-off, cancels core/BTC/tracking/channel/RFK/antenna work, flushes HCI and MAC queues, stops/deinitializes HCI, powers MAC off, and resets HCI.

### Channel, TX Power, and RFK

`rtw89_get_channel_params()` converts a cfg80211 chandef into driver channel fields, including center channel adjustments for 40/80/160 MHz and band mapping.

`rtw89_set_channel()` recalculates entity mode, sets PHY0/MAC0, and for non-AX chips also PHY1/MAC1. `__rtw89_set_channel()` prepares chip state, invokes chip `set_channel`, updates TX power, completes channel setup, notifies BTC on first activation or band change, handles RFK band changes, marks the entity active, and triggers pure-monitor RFK if needed.

`rtw89_chip_rfk_channel()` optionally force-selects a hardware entity before running chip RFK, then restores entity selection. This path is sensitive to chip generation, firmware RFK pre-notify support, monitor mode, and current entity mapping.

### TX Path

`rtw89_core_tx_write()` resolves a designated station or vif link, then delegates to `rtw89_core_tx_write_link()`. The link-level path accumulates traffic stats, parses WoW AKM data, fills `rtw89_core_tx_request`, updates TX descriptor info, sends wake notifications when needed, stores optional wait state in the skb control block, and writes the packet to HCI.

`rtw89_core_tx_update_desc_info()` classifies firmware command, management, and data frames. For management frames it picks management queues, fixed rates, MLD behavior, and optional management encryption. For data frames it picks TID/qsel/DMA, retry baseline rate, security CAM fields, HE QoS HTC handling, AMPDU fields, LLC header length, and special packet coexistence notification. Injected frames force explicit rate/bandwidth/GI selections from mac80211 TX control.

`rtw89_core_tx_btc_spec_pkt_notify()` detects EAPOL, ARP, DHCP, and ICMP packets and queues BTC notification work. These notifications affect coexistence policy while authentication, address resolution, DHCP, or latency-sensitive packets are in flight.

`rtw89_h2c_tx()` is the firmware-command TX path. It drops commands while power is off, builds firmware command descriptors, checks/reclaims H2C TX resources, writes to HCI, and kicks channel 12.

TX descriptor builders are versioned. AX and BE descriptor layouts use different field masks and body/info structures. The exported `rtw89_core_fill_txdesc*()` functions serialize `struct rtw89_tx_desc_info` into chip-specific little-endian descriptor words.

### RX Path

Bus/HCI code parses descriptors through one of `rtw89_core_query_rxdesc()`, `_v2()`, or `_v3()`. These functions decode packet length, descriptor lengths, packet type, PHY/MAC IDs, rate, bandwidth, GI/LTF, PPDU counter, encryption state, CRC/ICV state, address CAM IDs, security CAM IDs, RSSI reports, and payload offsets for AX and BE descriptor layouts.

`rtw89_core_rx()` branches non-Wi-Fi packets to C2H or PPDU-status handling. Wi-Fi packets update `ieee80211_rx_status`, handle AP power-save triggers, validate replay/order state for AX QoS encrypted data, and either queue frames for later PPDU matching or deliver them to mac80211.

PPDU status processing parses MAC PPDU info, validates PHY status headers, walks variable-length PHY status IEs, converts RPL to RSSI, runs antenna-diversity parsing, updates station RSSI/SNR/EVM EWMA values, then flushes queued matching frames with enriched PPDU data.

Before delivery, `rtw89_core_rx_to_mac80211()` normalizes band/rate indexes, updates per-device and per-vif statistics, adds monitor-mode HE/EHT radiotap metadata, validates signal presence, fixes scan/MCC frequency, and calls `ieee80211_rx_napi()`.

### Periodic and Workqueue Flow

`rtw89_track_work()` is the main periodic dynamic-management loop. It recalculates traffic stats, exits LPS while scanning is false, updates interrupt mitigation and BTC station state on traffic changes, then runs beamforming monitor, beacon tracking, PHY statistics, environment monitor, DIG, RFK track, RA, CFO, TX path diversity, antenna diversity, UL TB control, EDCCA, SAR, channel-context tracking, RF-kill polling, and MLO link decisions. It may re-enter LPS at the end.

`rtw89_track_ps_work()` runs a shorter power-save traffic window and enters LPS for quiet station/P2P-client vifs when beacon tracking allows it.

TXQ scheduling walks mac80211 TXQs per access category, reclaims TX resources, optionally waits to improve aggregation, dequeues packets, starts BA sessions when appropriate, writes frames, returns TXQs, kicks hardware queues, and reinvokes work if resources or aggregation timing require another pass.

Remain-on-channel start/end pauses channel contexts, sends nullfunc frames to signal power-save state, switches to ROC channel, adjusts RX filters, notifies mac80211 readiness/expiration, restores channel contexts, drains pending ROC TX queues, and coordinates IPS.

### Station, VIF, and MLO Flow

`rtw89_init_vif()` and `rtw89_init_sta()` prepare per-link instance arrays. In MLO mode, MAC IDs are spaced by the number of supported MLDs so each hardware link receives a deterministic per-link MAC ID.

`rtw89_vif_set_link()` and `rtw89_sta_set_link()` bind mac80211 link IDs to available driver link instances and add them to designated-link scheduling pools. The unset functions clear instance bitmaps and remove scheduling-list nodes.

Station link add/assoc/remove/disconnect paths coordinate regulatory 6 GHz recalculation, BTC role notifications, RFK, CAM setup/teardown, firmware role maintenance, CMAC/DMAC defaults, join info, RA association, beamforming state, UL TB association, beacon filtering, P2P retry limits, and DIG suspend/resume.

`rtw89_core_mlsr_switch()` implements MLO single-radio link switching by stopping queues, setting active links, optionally running RFK on the target link, recording MLSR mode, and waking queues.

## Dependencies

- Linux/mac80211/cfg80211 facilities: `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_txq`, `ieee80211_rx_status`, `wiphy_work`, NAPI, rfkill polling, station iteration, channel definitions, rate/capability structures, radiotap metadata, and skb helpers.
- Driver-local headers:
  - `cam.h` for CAM and security/address/BSSID/BA CAM handling.
  - `chan.h` for channel contexts, entity state, MCC/DBCC/MLO channel management.
  - `coex.h` for BTC notifications and BT request updates.
  - `efuse.h` for efuse and phycap parsing.
  - `fw.h` for firmware recognition, H2C/C2H, offload packets, beacon filtering, scan, logs, and feature checks.
  - `mac.h` for MAC init, TX/RX filters, register access, queue flushing, retry limits, beamforming, and CMAC/DMAC tables.
  - `phy.h` for RFK, PHY stats, DIG, CFO, antenna diversity, rate conversion, power, EDCCA, and PHY capability setup.
  - `ps.h` for IPS/LPS transitions.
  - `reg.h` for regulatory setup and 6 GHz recalculation.
  - `sar.h` for SAR capability and tracking.
  - `ser.h` for SER initialization.
  - `txrx.h` for descriptor definitions and TX/RX control block structures.
  - `util.h` and `wow.h` for utility and wake-on-wireless helpers.
- Chip-specific operations are accessed through `rtwdev->chip->ops`, `rtwdev->chip->mac_def`, and chip feature fields, making this file a dispatcher over chip-specific implementations.

## Integration Points

- Bus/HCI drivers allocate/free hardware through `rtw89_alloc_ieee80211_hw()` and `rtw89_free_ieee80211_hw()`, initialize core state, parse RX descriptors, fill TX descriptors, write TX frames, start/stop NAPI, and register/unregister mac80211 hardware.
- Firmware integration is broad: firmware readiness/recognition, H2C TX, C2H processing, role/join/CAM/beacon/general-packet commands, scan offload behavior, firmware logs, BA CAM initialization, RFE data loading, and firmware feature gates.
- mac80211 integration covers capability registration, supported bands, interface combinations, scan/ROC callbacks, TXQ scheduling, BA sessions, RX delivery, station/vif private data sizing, TID config, MLO active links, TDLS, AP power-save, and connection monitoring.
- Coexistence integration occurs at power on/off, initialization, scan transitions, switch band, special packets, station role start/end/disconnect, traffic changes, radio state, and BT request slot updates.
- Regulatory/SAR integration is present in supported band construction, 6 GHz subband spans, regulatory hints, SAR capability assignment, 6 GHz recalculation during station lifecycle, and periodic SAR tracking.
- Power-management integration spans PS mode selection, IPS work, LPS enter/leave decisions, nullfunc waits, low-power RX behavior, beacon tracking timeouts, and firmware/no-deep-PS feature checks.

## Risks

- Descriptor parsing is highly versioned. A mismatch between chip generation and `query_rxdesc`/`fill_txdesc` variant can corrupt offsets, rate fields, MAC IDs, security state, or payload delivery.
- PPDU status matching queues frames until matching PHY status arrives. Counter drift, invalid status length, or filtered frame types can lead to stale queue flushes with reduced PHY information.
- Several paths depend on RCU-protected vif/station/link state. Incorrect caller locking or stale link selection can produce `-ENOLINK`, skipped updates, or association/disassociation races.
- TX descriptor security handling assumes valid hardware key and CAM entries. Missing CAM entries log warnings and leave descriptors without expected encryption metadata.
- The AX-only PN/SN validation path drops skbs for suspected out-of-order replay cases; mistakes in descriptor security fields, TID state, or header parsing can drop valid QoS data.
- MLO support is gated by firmware features, channel-context support, AP link power-save constraints, and chip link counts. Changes to link counts or firmware capabilities require coordinated changes in allocation sizes, MAC ID spacing, and active-link switching.
- Power-save mode choice depends on HCI type, module parameter, chip support bits, and firmware feature flags. A wrong mode can cause hangs, missed RX, or failure to enter low power.
- Periodic tracking work performs many subsystem calls. Bugs in scan/running/forbidden-work guards can run dynamic-management operations during invalid power or scan states.
- RFK and channel switching temporarily force entity state in some cases; failure paths or wrong pre-notify assumptions could leave channel/PHY state inconsistent.
- Hardware capability registration is built from firmware-recognized features. If early firmware recognition differs from later firmware recognition, mac80211-visible capabilities may not match runtime support.

## Test and Build Signals

- Build signals:
  - A kernel/module build of `rtw89` should validate exported symbol signatures, descriptor struct/mask availability, chip-gen enum coverage, mac80211 API usage, and included subsystem contracts.
  - `static_assert()` checks 5 GHz UNII-4 channel table indexing.
- Registration and probe signals:
  - Logs from `rtw89_chip_info_setup()` should show expected CID/CV/AID/ACV/RFE.
  - `ieee80211_register_hw()` success, regulatory hint success, and RF-kill polling startup indicate the mac80211 registration path is coherent.
- TX signals:
  - Successful data/mgmt TX, H2C command TX, TX status wait completion, BA session setup, and absence of resource exhaustion warnings validate descriptor fill, queue mapping, and HCI integration.
  - Special packet paths can be observed through BTC notification side effects during EAPOL, ARP, DHCP, and ICMP traffic.
- RX signals:
  - Correct RX rates, RSSI, radiotap HE/EHT data in monitor mode, beacon/probe response scan frequencies, MCC channel correction, and stable PPDU queue flushing validate descriptor parsing and PHY-status matching.
  - CRC/ICV flagging and decrypted flags should match hardware security behavior.
- Lifecycle signals:
  - Association/disassociation should trigger CAM/join/role H2Cs, BTC role notifications, beacon filter updates, RA/beamforming changes, and RFK/6 GHz recalculation without warnings.
  - Start/stop should cleanly schedule/cancel all work, start/stop HCI, and avoid duplicate stop handling through `RTW89_FLAG_RUNNING`.
- Power/MLO signals:
  - IPS/LPS entry/exit under low traffic, nullfunc wait behavior, beacon tracking readiness, and MLSR link switching under RSSI thresholds exercise power-save and MLO control flow.
