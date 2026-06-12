# Research: sources/linux/drivers/net/wireless/ath/ath9k/xmit.c

## Purpose
`xmit.c` is the main ath9k transmit engine. It bridges mac80211 TX queues to ath9k DMA descriptors, implements AMPDU aggregation and BlockAck window tracking, programs rate/power/descriptor fields, handles TX completion and rate-control feedback, drains and schedules hardware queues, initializes TX descriptor resources, and provides the TX99 send primitive.

## Important APIs/Data Structures
- Public TX entry points include `ath_tx_start`, `ath_tx_cabq`, `ath9k_wake_tx_queue`, `ath_txq_schedule_all`, `ath_drain_all_txq`, `ath_tx_tasklet`, `ath_tx_edma_tasklet`, `ath_tx_init`, `ath_tx_node_init`, and `ath_tx_node_cleanup`.
- Aggregation control is exposed through `ath_tx_aggr_start`, `ath_tx_aggr_stop`, `ath_tx_aggr_sleep`, `ath_tx_aggr_wakeup`, and `ath9k_release_buffered_frames`.
- Queue setup/update APIs include `ath_txq_setup`, `ath_txq_update`, `ath_cabq_update`, `ath_draintxq`, and `ath_tx_cleanupq`.
- Core internal structures referenced are `struct ath_softc`, `struct ath_txq`, `struct ath_atx_tid`, `struct ath_node`, `struct ath_buf`, `struct ath_frame_info`, and `struct ath_tx_status`.
- Rate and duration helpers include `ath_pkt_duration`, `ath_update_max_aggr_framelen`, `ath_buf_set_rate`, `ath_get_rate_txpower`, and `ath_txchainmask_reduction`.
- Completion helpers include `ath_tx_process_buffer`, `ath_tx_complete_aggr`, `ath_tx_complete_buf`, `ath_tx_rc_status`, and `ath_tx_status`.

## Control Flow
Normal TX starts in `ath_tx_start`: prepare skb metadata, choose the TX queue, lock it, allocate/map an `ath_buf`, assign rates, fill descriptors, and add the buffer to hardware. mac80211 TXQ scheduling flows through `ath9k_wake_tx_queue` and `ath_txq_schedule`, which dequeues TID frames, forms a burst or aggregate, respects queue depth and BlockAck windows, fills descriptors, and starts DMA. Completion tasklets read hardware TX status, find completed descriptor chains, update queue depth, account airtime, update rate-control status, retry failed aggregate subframes, advance the BlockAck window, possibly send BARs, and queue completed skbs back to mac80211. Drain paths abort DMA, synthesize flush status, and return buffers.

## Dependencies
- Includes `<linux/dma-mapping.h>`, `ath9k.h`, and `ar9003_mac.h`.
- Depends heavily on mac80211 TXQ/rate/status APIs, DMA mapping APIs, ath9k hardware descriptor operations, power-save state, beacon state, Bluetooth coexistence limits, dynamic ACK sampling, PAPRD completion, and channel-context helpers.
- Uses hardware capability flags such as `ATH9K_HW_CAP_EDMA` to choose legacy DMA versus EDMA FIFO/status-ring behavior.

## Integration Points
- This file is the central integration point between mac80211, ath9k hardware queues, rate control, aggregation state, and DMA descriptors.
- Beacon/CAB traffic, U-APSD buffered release, TX99, PAPRD training packets, and normal data frames all converge on the same buffer/descriptor machinery.
- Hardware interrupt/tasklet paths call into TX completion processing, while mac80211 queue wake callbacks call into scheduling.

## Risks
- Locking is complex: TX queue locks, RCU, spin locks, and completion queues must be balanced to avoid races or reporting TX status while holding the wrong lock.
- AMPDU retry and BlockAck-window logic can stall a TID if sequence, BAR, or retry queues are mishandled.
- DMA mapping/unmapping and stale holding descriptors are critical; mistakes can leak buffers, reuse active descriptors, or break legacy DMA chaining.
- Queue-depth accounting drives scheduling and power-save behavior; off-by-one errors can stop traffic or overrun hardware.
- EDMA and non-EDMA paths differ substantially and need separate hardware coverage.

## Test/Build Signals
- Build coverage should include normal ath9k, EDMA-capable hardware, aggregation, TX99, and beacon/CAB paths.
- Runtime signals include sustained TCP/UDP throughput, AMPDU setup/teardown, power-save buffered frame release, beacon delivery, clean queue drain during reset, and accurate mac80211 TX status.
- Stress signals include no TX DMA reset errors, no stuck TIDs, no descriptor leaks, correct retry/rate-control reporting, and stable operation across suspend/resume or channel changes.
