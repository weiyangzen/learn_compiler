# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.h

## Purpose

`debugfs_htt_stats.h` is the ath11k debugfs contract for HTT extended statistics. It names the target-to-host TLV tags, defines the packed TLV payload layouts used for firmware statistics, and exposes the debugfs HTT stats entry points when `CONFIG_ATH11K_DEBUGFS` is enabled. The file is declarative rather than algorithmic: it lets parser and formatting code interpret firmware-provided HTT stats buffers for TX, RX, peer, PDEV, PHY, scheduling, ring, backpressure, TWT, OBSS PD, sounding, and beamforming diagnostics.

## Important APIs And Data Structures

- `enum htt_tlv_tag_t` maps firmware TLV tag IDs to host-side names. It covers core TX/RX PDEV stats, peer stats, scheduler/TQM stats, ring stats, CCA/TWT/resource stats, beamforming/OFDMA stats, PHY counters, and peer control-path TX/RX stats.
- Cookie and magic constants such as `HTT_STATS_COOKIE_LSB`, `HTT_STATS_COOKIE_MSB`, and `HTT_STATS_MAGIC_VALUE` support matching debugfs HTT stats requests and responses.
- Most payload structs are `u32` counter bundles matching firmware TLV wire layout. Examples include `htt_tx_pdev_stats_cmn_tlv`, `htt_tx_hwq_stats_cmn_tlv`, `htt_tx_tqm_cmn_stats_tlv`, `htt_rx_pdev_fw_stats_tlv`, `htt_tx_pdev_rate_stats_tlv`, `htt_rx_pdev_rate_stats_tlv`, `htt_phy_counters_tlv`, and `htt_peer_ctrl_path_txrx_stats_tlv`.
- Variable-length TLVs are explicitly modeled with `DECLARE_FLEX_ARRAY()` or open arrays, with comments naming the expected maximum or enum used for interpretation. Examples include underrun/flush/SIFS histograms, scheduler command arrays, TQM end-reason histograms, RX refill/error arrays, CCA/TWT/session arrays, and ring-full histograms.
- Bitfield macros such as `HTT_STATS_MAC_ID`, `HTT_TX_TID_STATS_SW_PEER_ID`, `HTT_PEER_DETAILS_VDEV_ID`, `HTT_TX_HWQ_STATS_MAC_ID`, and `HTT_SRING_STATS_*` define how combined firmware words are unpacked with `FIELD_GET()`.
- The public debugfs interface is `ath11k_debugfs_htt_stats_init()`, `ath11k_debugfs_htt_ext_stats_handler()`, and `ath11k_debugfs_htt_stats_req()`, with no-op inline stubs when debugfs support is disabled.

## Control Flow

This header has no runtime control flow of its own. The implied flow is:

1. Debugfs code issues an HTT extended stats request and records a cookie.
2. Firmware returns one or more extended stats messages containing TLV records.
3. Parser code reads the common TLV header from the HTT response, uses `enum htt_tlv_tag_t` to select a payload layout from this header, and formats counters into debugfs output.
4. For variable-length TLVs, the response length rather than the C struct size determines the number of array elements.
5. When `CONFIG_ATH11K_DEBUGFS` is unset, callers can still compile because the exported helpers collapse to inline no-ops or success.

## Dependencies

- Uses Linux kernel integer types, `GENMASK`, `GENMASK_ULL`, `BIT`, `DECLARE_FLEX_ARRAY`, and `__packed` conventions.
- Depends on ath11k/core types through forward usage of `struct ath11k`, `struct ath11k_base`, and `struct sk_buff` in exported prototypes.
- Reuses `struct htt_mac_addr` in several TLVs; that type is defined in `dp.h`, so consumers need include ordering or an include chain that provides it.
- Uses `ETH_ALEN` in `htt_peer_ctrl_path_txrx_stats_tlv`, tying the layout to kernel Ethernet address constants.

## Integration Points

- `debugfs_sta.c` includes this header to use peer stats request constants and the HTT peer stats request function for per-station debugfs files.
- HTT response handling code outside this file should use these TLV layouts when consuming `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` payloads from the datapath HTT channel.
- The constants align with `dp.h` HTT request/response framing definitions, especially extended stats request config and response message formats.
- Debugfs registration uses `ath11k_debugfs_htt_stats_init()` to expose user-facing controls, while RX HTT message handling uses `ath11k_debugfs_htt_ext_stats_handler()` to append formatted data to pending requests.

## Risks

- This file mirrors firmware ABI. Any mismatch in tag IDs, struct packing, field order, or array length interpretation can silently corrupt debugfs output.
- Many TLVs are variable-length and cannot safely be parsed with `sizeof(struct ...)` alone. Consumers must trust the TLV length field and validate enough bytes before indexing.
- Repeated macro names appear for some counter dimensions, such as TX PDEV spatial stream and rate counters. Accidental redefinition changes would affect many layouts.
- Several fields combine multiple values in a single `u32`; incorrect masks would produce plausible but wrong diagnostics.
- This header exposes diagnostic data only. Bugs may not break normal datapath operation, but they can mislead firmware/debug triage.

## Test And Build Signals

- Build signal: compile ath11k with `CONFIG_ATH11K_DEBUGFS=y`; without it, the inline stubs should still satisfy callers.
- Static validation should focus on packed layout warnings, flexible array usage, and missing definitions from include ordering.
- Runtime validation requires requesting representative HTT stats through debugfs and checking that multi-segment responses terminate on the firmware done bit and produce non-truncated text.
- Useful smoke coverage includes peer stats, PDEV TX/RX rate stats, ring stats, PHY stats, and a variable-length histogram TLV to exercise both fixed and flexible payload parsing.
