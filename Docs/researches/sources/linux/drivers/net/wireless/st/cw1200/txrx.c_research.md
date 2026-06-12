# Research: sources/linux/drivers/net/wireless/st/cw1200/txrx.c

## Purpose
This file implements the CW1200 mac80211 data path: transmit preparation, receive completion, TX confirmation handling, firmware retry-policy cache management, security key bookkeeping, and AP-mode link-id lifecycle. It bridges mac80211 `sk_buff` frames to WSM transmit descriptors and translates WSM receive/confirm indications back into mac80211 status callbacks.

## Important APIs/Data Structures
- `tx_policy_build()`, `tx_policy_get()`, `tx_policy_put()`, `tx_policy_upload_work()` maintain the firmware retry-policy table used by WSM instead of per-frame retry chains.
- `struct cw1200_txinfo` is a local TX staging bundle carrying skb, queue, rates, 802.11 header, destination address, station private data, and `struct cw1200_txpriv`.
- `cw1200_tx()` is the mac80211 TX entry point. It computes link ids, TID, crypto padding, DMA alignment, WSM header fields, BT coexistence priority, and rate policy before queueing.
- `cw1200_tx_confirm_cb()` maps WSM TX confirms to queue removal/requeue and `ieee80211_tx_status_skb()`.
- `cw1200_rx_cb()` maps WSM RX metadata to `ieee80211_rx_status`, strips firmware-handled crypto material and TSF trailers, filters special action/PS-Poll frames, and delivers to mac80211.
- `cw1200_alloc_key()`, `cw1200_free_key()`, `cw1200_upload_keys()` manage WSM key slots.
- `cw1200_find_link_id()`, `cw1200_alloc_link_id()`, `cw1200_link_id_work()`, `cw1200_link_id_gc_work()`, and `cw1200_link_id_reset()` manage firmware link-id mappings for AP/P2P traffic.

## Control Flow
TX starts in `cw1200_tx()`. The function rejects BH-error or invalid queues, derives a link id, adjusts power-save state for authentication frames, extracts QoS TID, reserves firmware crypto trailer space, fixes 2-byte alignment, drops firmware-owned BlockAck action frames, pushes `struct wsm_tx`, sets BT/EPTA priority, obtains a retry-policy id, then inserts the frame into the selected `cw1200_queue` under `ps_state_lock` and wakes the BH thread.

Retry policy lookup builds a normalized policy from mac80211 rates, deduplicates/sorts fallbacks, clamps retry counts, injects intermediate rates for a high-rate-to-1-Mbps firmware workaround, then finds or allocates one of eight cache entries. New policies schedule `tx_policy_upload_work()`, which calls `wsm_set_tx_rate_retry_policy()` and unlocks TX after upload.

TX confirmation arrives through WSM and calls `cw1200_tx_confirm_cb()`. `WSM_REQUEUE` with `WSM_TX_STATUS_REQUEUE` converts into suspend/resume handling and queue requeue. Normal confirms update ACK status/rate counts, trim software-added crypto trailers, remove the queued frame, and wake the BH thread.

RX starts in `cw1200_rx_cb()` after WSM metadata parsing. It validates join state and frame size, handles AP-mode PS-Poll locally when pending data exists, fills band/frequency/rate/signal fields, strips firmware-decrypted IV/ICV/MIC, removes optional TSF, filters BlockAck action frames, updates DTIM/beacon-filter work from beacons, applies PM stay-awake grace, and delivers immediately or queues early data for soft link ids.

AP link-id GC runs under a TX lock. It maps reserved/hard links with `wsm_map_link()`, resets stale soft links with `wsm_reset()`, remaps P2P action links when requested, purges RX queues on removal, and reschedules itself until no soft entries remain.

## Dependencies
The file depends on mac80211 and cfg80211 frame helpers, Linux skb/list/spinlock/workqueue APIs, CW1200 queue helpers, WSM command wrappers from `wsm.h`, driver state from `cw1200.h`, station state from `sta.h`, BH wakeups from `bh.h`, and debug counters from `debug.h`.

## Integration Points
- Called by mac80211 for TX and calls back to `ieee80211_tx_status_skb()`, `ieee80211_rx_irqsafe()`, and `ieee80211_sta_set_buffered()`.
- Consumed by `wsm.c` via `cw1200_tx_confirm_cb()` and `cw1200_rx_cb()`.
- Produces queued WSM frames consumed by `wsm_get_tx()` in `wsm.c`.
- Uses WSM commands for retry policies, key upload, reset, and link mapping.
- Coordinates with AP power-save work items such as multicast start/stop and link-id GC.

## Risks
- `tx_policy_clean()` unlocks TX queues inside the cache lock path and then unconditionally unlocks again; callers must ensure the queue-lock state matches expectations.
- Firmware ABI constraints make retry-policy cache exhaustion a hard TX stop; missed `tx_policy_put()` paths can stall all queues.
- RX crypto stripping uses local IV/ICV length constants because mac80211 does not expose them here; cipher layout drift would corrupt frames.
- Link-id state is split across spinlocks, WSM commands, delayed work, and firmware state, creating races around P2P remap, stale soft links, and queued early data.
- Many error paths intentionally drop frames without updating counters, limiting observability.

## Test/Build Signals
- Build coverage requires CW1200 with mac80211 enabled and should catch missing prototypes or firmware-ABI struct changes.
- Runtime signals are TX/RX debug counters, WSM retry-policy upload logs, queue lockups, TX confirm status, beacon/DTIM updates, and AP link-id warnings.
- Useful behavioral tests include association/auth TX, encrypted TX/RX for WEP/TKIP/CCMP, AP PS-Poll/multicast buffering, P2P public action frames, and forced WSM requeue/timeout paths.
