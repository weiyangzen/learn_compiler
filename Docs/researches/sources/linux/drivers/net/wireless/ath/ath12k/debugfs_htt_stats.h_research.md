# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.h

## Purpose

`debugfs_htt_stats.h` defines the debugfs-facing HTT extended statistics protocol used by ath12k. It is primarily a wire-format and TLV catalog: it names supported extended-stat requests, target-to-host confirmation headers, reset bitmap helpers, buffer sizing, and the many per-stat TLV payload structures that the debugfs stats implementation formats for userspace.

## Important APIs/Data Structures

- `ath12k_debugfs_htt_stats_register(struct ath12k *ar)` is the registration entry point for HTT stats debugfs files.
- `ath12k_debugfs_htt_ext_stats_handler(struct ath12k_base *ab, struct sk_buff *skb)` is the target-to-host extended-stats receive hook. It is compiled as a no-op inline when `CONFIG_ATH12K_DEBUGFS` is disabled.
- `ATH12K_HTT_STATS_BUF_SIZE`, `ATH12K_HTT_STATS_MAGIC_VALUE`, cookie masks, and reset bitmap macros define host-side request/response storage and bitmap encoding.
- `struct ath12k_htt_extd_stats_msg` represents the HTT extended-stats confirmation with `info0`, `cookie`, `info1`, and variable TLV data.
- `enum ath12k_dbg_htt_ext_stats_type` enumerates requestable stats families such as pdev TX/RX, scheduler, TQM, SRNG, CCA, latency, FSE, AST, puncture, TDMA, MLO, RTT, and channel switch stats.
- `enum ath12k_dbg_htt_tlv_tag` maps target TLV tags to payload structures in this header.
- The many `struct ath12k_htt_*_tlv` definitions describe concrete payloads for TX/RX rate counters, TQM, scheduler, self-generated frames, CCA, OBSS, latency, UL trigger, FSE, TXBF, pager, PHY, AST, RTT, and channel-switch reporting.
- `struct debug_htt_stats_req` tracks a debugfs request with the selected stats type, pdev id, cookie, completion, and output buffer state.

## Control Flow

This header does not implement control flow directly, but it defines the protocol shape used by the implementation. A debugfs read path registers files via `ath12k_debugfs_htt_stats_register`, sends an HTT extended-stats request with a cookie, and receives one or more `ath12k_htt_extd_stats_msg` segments. `info1` carries a TLV length and the `ATH12K_HTT_T2H_EXT_STATS_INFO1_DONE` bit so the handler can append partial TLVs until the target marks the request complete.

## Dependencies

- Includes `dp_htt.h`, so this header depends on the HTT command and transport definitions from the datapath HTT layer.
- Uses Linux/kernel primitives and types indirectly through included ath12k headers: `GENMASK`, `BIT`, `__le32`, `__le64`, `sk_buff`, `completion`, and packed wire structs.
- The conditional handler declaration depends on `CONFIG_ATH12K_DEBUGFS`.

## Integration Points

- `dp_htt.c` routes `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` messages to `ath12k_debugfs_htt_ext_stats_handler`.
- `dp_htt.h` declares `ath12k_dp_tx_htt_h2t_ext_stats_req`, whose `struct htt_ext_stats_cfg_params` and cookie fields pair with this header's response structures and cookies.
- Debugfs code uses the type and TLV enums to translate user-selected stats into HTT requests and to format target responses into the debugfs output buffer.

## Risks

- The file is a large firmware ABI surface; incorrect field widths, array counts, or TLV tag values can silently corrupt stats parsing.
- Several counters are densely packed bitfields, so endian conversion and `GENMASK` usage must match target firmware exactly.
- The fixed `ATH12K_HTT_STATS_BUF_SIZE` may truncate output if new stats families grow without corresponding buffer or pagination changes.
- The debugfs-off stub drops extended-stats confirmations, so callers must not rely on these stats when debugfs is disabled.

## Test/Build Signals

- The `CONFIG_ATH12K_DEBUGFS` guard is the primary build signal: debugfs builds require a real handler, non-debugfs builds compile an empty inline.
- Compile-time structure layout is important because most structs are `__packed` firmware messages.
- Runtime error signals are expected in the implementation that consumes this header: invalid TLV tags, mismatched lengths, incomplete `DONE` handling, and failed request completions should surface as debugfs read failures or warnings.
