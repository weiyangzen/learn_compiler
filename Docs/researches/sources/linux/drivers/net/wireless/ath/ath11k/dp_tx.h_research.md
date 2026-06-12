# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp_tx.h

## Purpose

`dp_tx.h` declares the transmit-side Data Path interface for ath11k. It connects mac80211 frame submission, WBM/TCL completion processing, REO command submission, HTT version/stat/filter configuration, and monitor-mode HTT setup.

## Important APIs/Data Structures

- `struct ath11k_dp_htt_wbm_tx_status` is a compact HTT completion status object carrying `msdu_id`, ACK state, ACK RSSI, and peer id.
- `ath11k_dp_tx()` is the main packet enqueue entry point.
- `ath11k_dp_tx_completion_handler()` drains TX completion rings and returns skbs to mac80211 or frees internal buffers.
- `ath11k_dp_tx_update_txcompl()` updates per-peer TX rate/stat state from HAL completion metadata.
- `ath11k_dp_tx_send_reo_cmd()` sends REO commands and optionally registers callbacks for status handling.
- HTT control APIs include version request, PPDU stats request, extended stats request, RX ring filter setup, monitor-mode ring configuration, and full monitor setup.

## Control Flow

Callers submit skbs through `ath11k_dp_tx()`, which maps them to TCL rings. Completion interrupt/NAPI paths call `ath11k_dp_tx_completion_handler()` to parse WBM release descriptors and finish skbs. Configuration paths use HTT helpers to ask firmware to set up rings, filters, monitor mode, and stats streams. REO command callers, including RX peer/TID management, enter through `ath11k_dp_tx_send_reo_cmd()`.

## Dependencies

The header includes `core.h` and `hal_tx.h`, and its prototypes reference ath11k core objects, `dp_rx_tid`, `ath11k_hal_reo_cmd`, HAL REO command/status enums, `hal_tx_status`, `sk_buff`, and HTT filter/stat parameter structures.

## Integration Points

This header is shared between TX datapath code, RX REO/TID code, pdev setup, debugfs statistics, and monitor configuration. It is an explicit cross-link between RX and TX: RX REO queue maintenance relies on TX-side REO command submission, while monitor RX setup relies on TX-side HTT host-to-target messages.

## Risks

The completion and REO command APIs are callback- and descriptor-driven; changing signatures or ownership expectations can produce skb lifetime bugs, unbalanced DMA maps, or stalled REO descriptor cleanup. Monitor/filter APIs are firmware-contract sensitive, so field-level mismatches may silently disable RX visibility or stats.

## Test/Build Signals

Build signals include successful compilation of TX, RX, and debugfs users. Runtime signals include successful HTT version negotiation, normal data TX with completions, correct ACK reporting to mac80211, no unknown `msdu_id` warnings, working extended TX stats, and monitor mode producing expected RX status traffic.
