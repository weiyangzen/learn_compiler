# Research: sources/linux/drivers/net/wireless/mediatek/mt76/agg-rx.c

## Purpose

This file implements mt76 receive-side A-MPDU reorder buffering. It handles Block Ack session start/stop, sequence-number windowing, BAR control frames, timeout-based release, duplicate/drop handling, and ordered delivery to the normal RX completion path.

## Important APIs and Data Structures

- `struct mt76_rx_tid` stores reorder state: head sequence number, window size, TID number, buffered frames, delayed work, lock, started/stopped flags, and RCU lifetime.
- `mt76_rx_aggr_reorder()` is the main per-SKB reorder entry point.
- `mt76_rx_aggr_start()` allocates and publishes a reorder buffer for a WCID/TID.
- `mt76_rx_aggr_stop()` removes the reorder buffer, drains pending frames, cancels delayed work, and frees with RCU.
- Internal helpers release sequential frames, release up to a sequence number, process BAR frames, and run timeout work.

## Control Flow

Incoming SKBs are initially appended to the caller-provided completion queue. If the frame is not aggregated, BAR control frames may still advance a reorder window. Aggregated frames locate the WCID/TID reorder context under RCU, validate sequence ordering, drop old duplicates, deliver in-order frames immediately, or buffer out-of-order frames by sequence modulo window size.

When a new frame falls beyond the current reorder window, older frames are released to make room. Buffered frames store `reorder_time`; delayed work scans for expired gaps and releases frames up to timed-out sequence numbers, then reschedules itself if frames remain.

Session start stops any old session first, allocates a flexible reorder buffer sized to the negotiated BA window, initializes work and locks, and publishes it through RCU. Session stop replaces the RCU pointer with NULL, marks the TID stopped, frees buffered SKBs, cancels work, and defers structure freeing.

## Dependencies

The file depends on `mt76.h`, mac80211 sequence helpers, SKB queues, delayed work, RCU, spinlocks, jiffies, and mt76 RX completion. It expects `struct mt76_rx_status` in `skb->cb` to contain WCID, sequence number, QoS control, aggregation flags, and reorder timestamps.

## Integration Points

- Driver RX paths call `mt76_rx_aggr_reorder()` before final RX completion.
- mac80211 BA-session callbacks call `mt76_rx_aggr_start()` and `mt76_rx_aggr_stop()`.
- `mt76_rx_complete()` receives released frames from reorder work and normal processing.
- WCID aggregation pointers connect per-peer/TID state to incoming RX status.

## Risks

- Sequence arithmetic must use mac80211 helpers to handle 12-bit wraparound correctly.
- The function queues the incoming SKB before deciding to buffer or drop it, so unlinking must be exact.
- RCU pointer replacement and delayed work cancellation must prevent use-after-free.
- Timeout tuning differs by TID and may affect latency versus reordering quality.
- BAR handling is ignored for 802.3 RX frames, which is intentional but must remain aligned with RX status semantics.

## Test/Build Signals

Build coverage comes from `agg-rx.o` in the mt76 core object. Runtime signals include successful BA session negotiation, in-order delivery under packet reordering, duplicate-drop behavior, BAR-triggered release, timeout release when frames are missing, and clean session teardown without delayed-work or RCU warnings.
