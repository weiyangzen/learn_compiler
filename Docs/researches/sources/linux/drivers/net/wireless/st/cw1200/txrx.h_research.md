# Research: sources/linux/drivers/net/wireless/st/cw1200/txrx.h

## Purpose
This header declares the CW1200 data-path interface shared between mac80211-facing TX/RX code, the WSM transport layer, queue destructors, key management, and AP link-id work items.

## Important APIs/Data Structures
- `struct tx_policy` stores firmware retry-policy contents as three little-endian words or twelve raw bytes, plus defined-rate count, usage count, retry count, and upload state.
- `struct tx_policy_cache_entry` links a policy into LRU/free lists.
- `struct tx_policy_cache` owns the fixed eight-entry cache, used/free lists, and spinlock.
- TX-policy API: `tx_policy_init()`, `tx_policy_upload_work()`, `tx_policy_clean()`.
- TX API: `cw1200_rate_mask_to_wsm()`, `cw1200_tx()`, `cw1200_skb_dtor()`.
- WSM callbacks: `cw1200_tx_confirm_cb()` and `cw1200_rx_cb()`.
- Security helpers: `cw1200_alloc_key()`, `cw1200_free_key()`, `cw1200_free_keys()`, `cw1200_upload_keys()`.
- Link-id helpers/work: `cw1200_find_link_id()`, `cw1200_alloc_link_id()`, `cw1200_link_id_work()`, `cw1200_link_id_gc_work()`, and `cw1200_link_id_reset()`.

## Control Flow
The header separates entry points by subsystem. mac80211 calls `cw1200_tx()`, WSM receive handling calls the confirm/RX callbacks, queue cleanup calls `cw1200_skb_dtor()`, and workqueue code invokes retry-policy upload or link-id maintenance. The fixed cache size and `CW1200_LINK_ID_GC_TIMEOUT` constants shape the runtime behavior implemented in `txrx.c`.

## Dependencies
It includes `linux/list.h` and relies on forward declarations for `ieee80211_hw`, `sk_buff`, WSM TX/RX structs, and `cw1200_txpriv`. The concrete definitions are provided by mac80211, WSM, queue, and driver-private headers in implementation files.

## Integration Points
- Included by CW1200 core, WSM, queue, and station-management code that needs data-path callbacks.
- The retry-policy structures mirror the firmware command format used through `wsm_set_tx_rate_retry_policy()`.
- Link-id APIs are consumed by AP and P2P paths to map stations to firmware link ids.

## Risks
- The eight-entry retry-policy cache is a firmware-visible resource; changing structure layout or cache size without matching firmware support would break TX.
- `usage_count` is an 8-bit field, so unbalanced gets/puts or unusually deep queueing can overflow silently.
- Forward declarations keep compile coupling low but make type mismatches show up only in implementation consumers.

## Test/Build Signals
- Compile checks should verify all declared callbacks match their implementation and WSM/mac80211 call sites.
- Runtime signal for this interface is mostly indirect: successful TX policy upload, correct skb destructor behavior, key slot upload, and AP link-id cleanup.
