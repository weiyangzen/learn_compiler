# Research: sources/linux/drivers/net/wireless/ath/ath11k/mac.h

## Purpose
This header exposes the ath11k MAC-layer contract used by the rest of the driver. It centralizes capability bit definitions, keepalive constants, scan/11d constants, and function declarations for mac80211 registration, VIF lookup, rate conversion, beacon handling, TX drain/completion, keepalive setup, regulatory TPC filling, and firmware stats requests.

## Important APIs/Data Structures
`struct ath11k_generic_iter` carries an `ath11k` pointer and return code for iterator callbacks. The exported monitor filter object is `ath11k_mac_mon_status_filter_default`.

The main APIs are lifecycle functions (`ath11k_mac_allocate`, `ath11k_mac_register`, `ath11k_mac_unregister`, `ath11k_mac_destroy`), scan helpers (`ath11k_mac_11d_scan_start`, `ath11k_mac_11d_scan_stop`, `ath11k_mac_scan_finish`), VIF/radio lookup helpers (`ath11k_mac_get_arvif`, `ath11k_mac_get_ar_by_vdev_id`, `ath11k_mac_get_ar_by_pdev_id`), rate conversion helpers, and operational helpers such as `ath11k_mac_peer_cleanup_all`, `ath11k_mac_drain_tx`, `ath11k_mac_wait_tx_complete`, and `ath11k_mac_fw_stats_request`.

## Control Flow
The header itself has no executable control flow. It defines the MAC functions that other subsystems call during driver boot, mac80211 registration, scan completion, peer cleanup, beacon processing, regulatory updates, and firmware-stat collection. The declared lookup helpers make vdev and pdev IDs the common routing keys from firmware events back to the relevant `ath11k`, `ath11k_vif`, or mac80211 object.

## Dependencies
It includes `<net/mac80211.h>`, `<net/cfg80211.h>`, and `wmi.h`, so callers inherit mac80211/cfg80211 types, WMI command/event structures, and ath11k private type declarations. Several prototypes depend on data structures defined elsewhere in ath11k, including `struct ath11k_vif`, `struct ath11k_base`, `struct stats_request_params`, and firmware rate/encryption enums.

## Integration Points
PCI/QMI/core startup paths eventually depend on these MAC lifecycle entry points to expose radios to mac80211. Regulatory code calls `ath11k_mac_11d_scan_stop` and TPC helpers. Peer and datapath code use MAC lookup helpers to bind WMI/HTT events to vdevs and pdevs. Rate conversion declarations are shared with RX/TX status reporting and userspace-visible station statistics.

## Risks
The bit definitions for HT/VHT capabilities and WMI rate-control flags are firmware ABI values; mismatches change advertised capabilities or firmware behavior. The keepalive constants deliberately disable firmware keepalive behavior by using very large intervals, so changing them may interfere with hostapd-managed keepalives. The typo-like `WMI_VHT_CAP_MAX_AMPDU_LEN_EXP_SHIT` spelling is part of the local macro API and must be used consistently.

## Test/Build Signals
Build coverage comes from any ath11k configuration that compiles MAC, WMI, regulatory, and datapath code together. Runtime signals include successful mac80211 registration, correct advertised HT/VHT/HE capabilities, successful vdev lookup from firmware events, working 11d scan stop/start behavior, valid TX/RX rate reporting, and no unresolved references from the declared MAC APIs.
