# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_htt.h

## Purpose

`dp_htt.h` defines the Host-Target Transport protocol contract used by the ath12k datapath. It provides packed host-to-target command formats, target-to-host event formats, ring IDs/types, TLV filters, PPDU stats structures, MLO timestamp messages, extended-stats request structures, bit masks, constants, and public HTT function prototypes.

## Important APIs/Data Structures

- Host-to-target message enums and structs include `enum htt_h2t_msg_type`, `struct htt_ver_req_cmd`, `struct htt_srng_setup_cmd`, `struct htt_ppdu_stats_cfg_cmd`, `struct htt_rx_ring_selection_cfg_cmd`, `struct htt_tx_ring_selection_cfg_cmd`, and `struct htt_ext_stats_cfg_cmd`.
- Ring definitions include `enum htt_srng_ring_type` and `enum htt_srng_ring_id`, mapping HAL/datapath rings to firmware HTT ring concepts.
- RX/TX monitor filter structures `struct htt_rx_ring_tlv_filter` and `struct htt_tx_ring_tlv_filter` carry packet type, TLV, DMA length, offset, and word-mask selection fields.
- Target-to-host message structures include `struct htt_t2h_version_conf_msg`, peer map/unmap events, `struct ath12k_htt_ppdu_stats_msg`, `struct htt_tlv`, and `struct ath12k_htt_mlo_offset_msg`.
- PPDU stats definitions include tag enums, common/user rate/completion/BA structs, extraction macros, `struct htt_ppdu_user_stats`, `struct htt_ppdu_stats`, and `struct htt_ppdu_stats_info`.
- Extended stats config uses `struct htt_ext_stats_cfg_params` and default config macros for debugfs stats requests.
- Public prototypes expose HTT connect, SRNG setup, T2H handler, TLV iterator, version request, PPDU stats request, ext-stats request, RX/TX filter setup, and monitor ring config.

## Control Flow

The header defines message layouts consumed by `dp_htt.c`. During initialization, the host sends a version request and SRNG setup commands using these structs. During operation, firmware sends T2H messages whose first bits identify the type; PPDU messages contain nested HTT TLVs parsed with tag/length masks; peer map/unmap messages synchronize peer IDs; MLO offset messages update timestamp calibration; extended-stat confirmations are routed to debugfs.

Monitor configuration uses the RX/TX ring selection command structs and filter flag macros to tell firmware which packet categories and TLVs to DMA to host monitor rings. Extended stats use config params and cookies to pair a debugfs request with one or more target responses.

## Dependencies

- Forward declares `struct ath12k_dp` and otherwise relies on ath12k core types, Linux endian types, bit masks, SKBs, and HAL/mac80211 constants through including files.
- The definitions are tightly coupled to `dp_htt.c`, `debugfs_htt_stats.h`, and ring state from `dp.h`.
- Many fields are firmware ABI bitfields and are encoded/decoded with `le32_encode_bits`, `le32_get_bits`, and related helpers in implementation files.

## Integration Points

- `dp_htt.c` implements all declared APIs and uses nearly every command/event struct.
- `debugfs_htt_stats.h` includes this header for HTT extended-stats request and transport types.
- `dp.c` and RX monitor setup provide HAL ring IDs and sizes that are translated into HTT ring setup/filter commands.
- Peer map and PPDU stats structures connect firmware peer IDs to datapath peer state.

## Risks

- Packed firmware ABI structures must match target firmware exactly. Reordering fields or changing widths will break communication.
- Several filter macro names contain historical typos such as `FLASG`; renaming them without updating all users would break builds.
- Bitfield values for ring IDs, TLV tags, rate flags, and message types are protocol constants. Adding hardware support requires verifying firmware compatibility.
- PPDU stats arrays are bounded by `HTT_PPDU_STATS_MAX_USERS` and `HTT_PPDU_DESC_MAX_DEPTH`; firmware reports beyond those limits are rejected or dropped by implementation.
- Extended-stats default config constants are broad masks; misuse can request large outputs and stress fixed debugfs buffers.

## Test/Build Signals

- Build signals include successful compilation of `dp_htt.c` command packing and all public prototypes.
- ABI-sensitive runtime signals include successful HTT version negotiation with `HTT_TARGET_VERSION_MAJOR`, peer map/unmap processing, PPDU stats parsing, monitor filter configuration, and extended-stat request/response cookie matching.
- Tests or traces should inspect failed HTC sends, unexpected T2H message types, TLV parse failures, invalid pdev ids, and monitor rings that produce no data after filter setup.
