# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil_types.h

## Purpose

`fwil_types.h` is the firmware-interface type catalog for brcmfmac. It defines little-endian request and response layouts, constants, flags, and small enums used when the driver sends firmware commands, iovars, scan requests, security material, P2P requests, wake-on-wireless settings, preferred-network offload settings, and statistics queries.

The file is intentionally declarative: it has no executable control flow, but it is a core ABI boundary between host C code and Broadcom/Cypress firmware. Most structs are serialized directly into command buffers, so field order, endian annotations, flexible array placement, and fixed-size limits matter.

## Important APIs/Data Structures

- Scan and discovery structures: `brcmf_scan_params_le`, `brcmf_scan_params_v2_le`, `brcmf_escan_params_le`, `brcmf_escan_result_le`, `brcmf_bss_info_le`, `brcmf_scan_results`, `brcmf_join_params`, and `brcmf_ext_join_params_le`.
- P2P/action-frame structures: `brcmf_fil_p2p_if_le`, `brcmf_fil_action_frame_le`, and `brcmf_fil_af_params_le`.
- Security structures: `brcmf_wsec_key`, `brcmf_wsec_key_le`, `brcmf_wsec_pmk_le`, `brcmf_wsec_sae_pwd_le`, `brcmf_pmksa`, `brcmf_pmksa_v2`, `brcmf_pmksa_v3`, `brcmf_pmk_list_le`, `brcmf_pmk_list_v2_le`, and `brcmf_pmk_op_v3_le`.
- Station and channel reporting: `brcmf_sta_info_le`, `brcmf_scb_val_le`, `brcmf_channel_info_le`, `brcmf_fil_chan_info_le`, `brcmf_chanspec_list`, and `brcmf_pktcnt_le`.
- Offload and wake definitions: ARP offload flags, `BRCMF_WOWL_*` wake bits, `brcmf_fil_wowl_pattern_le`, PNO structs, GSCAN structs, and `brcmf_mkeep_alive_pkt_le`.
- Regulatory and device metadata: `brcmf_fil_country_le`, `brcmf_rev_info_le`, `brcmf_wlc_version_le`, and association-list structs.

## Control Flow

There is no runtime flow in this header. The implied flow is construction by higher-level code, conversion with `cpu_to_le*` or direct byte copies, firmware command submission, then parsing firmware-returned buffers using these layouts. Variable-length records are represented with flexible arrays or one-element trailing arrays, requiring callers to compute buffer sizes before allocation and transmission.

## Dependencies

This header depends on kernel networking and 802.11 constants such as `ETH_ALEN`, `IEEE80211_MAX_SSID_LEN`, `WLAN_MAX_KEY_LEN`, and PMK/PMKID sizes. It uses Linux fixed-endian types (`__le16`, `__le32`, `__le64`, `__be16`, `__be32`) to document wire order. It also depends on macros such as `BIT`, `DECLARE_FLEX_ARRAY`, and `__counted_by`.

## Integration Points

`p2p.c` uses `brcmf_fil_p2p_if_le`, `brcmf_fil_af_params_le`, scan parameter structs, and constants such as `BRCMF_FIL_ACTION_FRAME_SIZE`, `BRCMF_ESCAN_REQ_VERSION`, `BRCMF_SCAN_PARAMS_COUNT_MASK`, and `DOT11_BSSTYPE_ANY`. Firmware command helpers in other brcmfmac files consume the scan, join, country, security, and offload structs. The header provides shared ABI definitions used by cfg80211-facing logic and lower-level firmware I/O code.

## Risks

The main risk is ABI drift: changing layout, type size, endian annotation, or trailing-array convention can break firmware interaction without a compiler error. Many buffers contain caller-sized flexible data, so incorrect length calculations can truncate firmware requests or overrun allocations. Some structs have versioned variants, such as scan params and PMKSA data, so callers must choose versions that match firmware capabilities.

## Test/Build Signals

Build signals are mostly compile-time: missing constants or bad struct declarations will fail broad brcmfmac builds. Runtime validation comes indirectly from scan, association, P2P, security, WoWLAN, PNO, and country-code operations succeeding against firmware. Meaningful tests should exercise command paths that serialize these layouts, especially versioned scan/PMKSA flows and variable-length PNO/GSCAN/download buffers.
