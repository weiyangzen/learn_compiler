# Research: sources/linux/drivers/net/wireless/ti/wlcore/tx.c

## Purpose
`tx.c` implements the common wlcore transmit path for TI WiLink wireless devices. It maps mac80211 SKBs to firmware host-link IDs, allocates firmware TX descriptors and memory blocks, fills hardware TX descriptors, aggregates frames into the wlcore bus buffer, pushes them to device memory, processes firmware TX-completion results, resets or flushes TX queues, and manages mac80211 queue stop/wake reasons.

## Important APIs/Data Structures
- Public functions exported through `tx.h` include `wl1271_tx_work()`, `wlcore_tx_work_locked()`, `wlcore_tx_complete()`, `wl12xx_tx_reset_wlvif()`, `wl12xx_tx_reset()`, `wl1271_tx_flush()`, `wl12xx_tx_get_hlid()`, `wl1271_handle_tx_low_watermark()`, `wl12xx_rearm_rx_streaming()`, `wlcore_calc_packet_alignment()`, `wl1271_free_tx_id()`, and queue stop/wake helpers.
- `wl->tx_frames_map`, `wl->tx_frames[]`, and `wl->tx_frames_cnt` track SKBs submitted to firmware but not yet completed.
- `wl->tx_queue_count[]`, `wlvif->tx_queue_count[]`, and per-link `wl->links[hlid].tx_queue[]` hold driver-side queues by access category.
- `struct wl1271_tx_hw_descr` is prepended to each SKB and populated with length, memory-block allocation, timestamps, lifetime, rate policy, session counter, ID, TID, and HLID.
- `struct wl1271_tx_hw_res_if` and `struct wl1271_tx_hw_res_descr` carry firmware completion counters and per-packet TX result status.
- `active_hlids` is built while sending data frames and passed to `wl12xx_rearm_rx_streaming()` to keep RX streaming alive for active STA links.

## Control Flow
Transmission begins when mac80211 or wlcore schedules `wl1271_tx_work()`. The work handler takes `wl->mutex`, resumes runtime PM, calls `wlcore_tx_work_locked()`, then autosuspends or queues recovery on bus failure.

`wlcore_tx_work_locked()` first exits unless the core is ON. It repeatedly dequeues an SKB with `wl1271_skb_dequeue()`, resolves the `wl12xx_vif` from SKB control data unless the SKB is the reusable dummy packet, and calls `wl1271_prepare_tx_frame()`. That preparation validates the SKB and HLID, adds TKIP header space when required, updates default WEP key state, allocates a TX ID and firmware memory blocks in `wl1271_tx_allocate()`, fills the descriptor in `wl1271_tx_fill_hdr()`, handles AP authentication/in-connection side effects, copies the padded frame into `wl->aggr_buf`, and returns the aligned packet length.

If preparation returns `-EAGAIN`, the aggregation buffer is full: the SKB is requeued at the head, the current aggregate is finalized through `wlcore_hw_pre_pkt_send()`, and `wlcore_write_data()` pushes it to `REG_SLV_MEM_DATA`. If preparation returns `-EBUSY`, firmware memory is full: the SKB is requeued, `WL1271_FLAG_FW_TX_BUSY` is set, and aggregation stops. Other preparation failures free or requeue the dummy packet without propagating recovery-oriented errors. After the loop, any remaining aggregate is sent, older hardware may receive an end-of-transaction write to `WL12XX_HOST_WR_ACCESS`, low-watermark queue wakeups run, and RX streaming timers are refreshed.

Queue selection is two-level. `wlcore_select_ac()` chooses the non-empty access category with the fewest firmware-allocated packets, with mac80211 queue mappings converted by `wl1271_tx_get_queue()`. `wl1271_skb_dequeue()` then round-robins across VIFs and links, prefers hardware-designated high-priority links through `wlcore_hw_lnk_high_prio()`, records a fallback low-priority HLID, handles the system HLID, and finally emits a pending dummy packet if no normal SKB is available.

TX completion runs in `wlcore_tx_complete()`. It reads the firmware result interface from `memmap->tx_result`, writes the host counter back to acknowledge all firmware results, derives the number of new results from `fw_counter - wl->tx_results_count`, and passes each ring entry to `wl1271_tx_complete_packet()`. Completion validates the TX ID, updates mac80211 status ACK/rate/retry fields, strips wlcore and optional TKIP header padding, queues the SKB to `deferred_tx_queue`, schedules `netstack_work`, and frees the TX ID.

Reset/flush paths drain driver queues and in-flight frames. `wl1271_tx_reset_link_queues()` completes queued SKBs back to mac80211 with failure status and adjusts queue counters. `wl12xx_tx_reset_wlvif()` frees all links for a VIF, and `wl12xx_tx_reset()` clears queues and in-flight SKBs after severe failures. `wl1271_tx_flush()` stops queues, repeatedly forces TX work until queues and TX frames empty or a timeout expires, then forcibly resets link queues and wakes queues.

## Dependencies
- Linux kernel and mac80211 APIs: SKB queues, `ieee80211_tx_info`, TX status reporting, runtime PM, workqueues, timers, mutexes, spinlocks, bitmaps, and 802.11 frame helpers.
- wlcore headers: `wlcore.h`, `tx.h`, `event.h`, `hw_ops.h`, `ps.h`, `io.h`, and debug helpers.
- Chip-family operations are accessed through `wlcore_hw_*()` wrappers for TX block calculation, descriptor layout, checksum metadata, pre-send padding, link priority, and spare-block policy.
- Firmware command and AP/PS helpers include `wl12xx_cmd_set_default_wep_key()`, `wl1271_acx_set_inconnection_sta()`, `wlcore_update_inconn_sta()`, `wl12xx_ps_link_start()`, and recovery scheduling.

## Integration Points
- `wlcore/main.c` calls `wl12xx_tx_get_hlid()` from the mac80211 TX callback, calls `wlcore_tx_work_locked()` in immediate TX contexts, registers `wl1271_tx_work()` with `INIT_WORK()`, and installs vendor/mac80211 state that this file consumes.
- `wl12xx/main.c` uses `wlcore_tx_complete()` from lower-device interrupt handling.
- Lower chip drivers (`wl12xx`, `wl18xx`) provide the `wlcore_ops` implementations that determine descriptor memory layout, block accounting, and link priority.
- Queue stop/wake helpers coordinate with mac80211 queues using per-VIF `hw_queue_base` and `queue_stop_reasons[]`.

## Risks
- TX ID and firmware block accounting must remain balanced across allocation, completion, reset, dummy packet reuse, and failure paths; leaks can wedge TX or corrupt SKB ownership.
- `wl1271_skb_queue_head()` assumes a non-dummy SKB has a non-null `wlvif`; callers that pass NULL for a normal frame would dereference it.
- Queue counters are split across global, VIF, and link state and protected partly by `wl_lock`; mismatched increments/decrements would lead to queue starvation or warnings.
- Descriptor manipulation changes SKB headroom and data offsets. TKIP extra-space relocation and completion-side restoration are sensitive to header length and cipher metadata.
- Firmware result counter wrap/overflow is only warned on; if results exceed `TX_HW_RESULT_QUEUE_LEN`, status association may be unreliable.
- The TX path intentionally suppresses most `wl1271_prepare_tx_frame()` failures to avoid unnecessary recovery. Real firmware command failures depend on lower layers queuing recovery.

## Test/Build Signals
- Build requires wlcore plus lower TI WiLink drivers and mac80211/cfg80211 kernel APIs; compile failures would usually appear around descriptor structs, `wlcore_hw_*()` wrappers, or exported prototypes in `tx.h`.
- Runtime signals include `DEBUG_TX`, `DEBUG_CRYPT`, `DEBUG_MAC80211`, warnings for illegal TX result IDs, TX result overflow, queue-counter underflow, and flush timeout warnings.
- Functional coverage should exercise STA/AP TX, multicast/broadcast AP TX, off-channel TX, EAPOL priority handling, WEP/TKIP/GEM key paths, dummy packet TX, firmware busy, aggregation-buffer full, TX completion, queue stop/wake reasons, suspend/resume, and forced flush/reset.
