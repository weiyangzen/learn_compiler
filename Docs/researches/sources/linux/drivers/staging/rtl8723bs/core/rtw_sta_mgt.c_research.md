# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_sta_mgt.c

## Purpose

`rtw_sta_mgt.c` manages `struct sta_info` lifetime and lookup for the rtl8723bs driver. It owns initialization of the fixed station pool, allocation/free of station entries, hash-list membership, broadcast/multicast station setup, per-station transmit/receive queue cleanup, reorder timer cleanup, MAC ID release, and simple WLAN ACL decisions.

The file is a central state owner for both station-mode peers and AP-mode clients. Other data-path code relies on its station lookup results to select encryption keys, transmit queues, rate state, and power-save behavior.

## Important APIs/Data Structures

- `_rtw_init_stainfo(struct sta_info *psta)` zeroes and reinitializes a station entry, including locks, list heads, sleep queue, per-station xmit/recv private state, association/auth lists, capability flags, HT compatibility counters, and keepalive state.
- `_rtw_init_sta_priv(struct sta_priv *pstapriv)` allocates an aligned fixed array of `NUM_STA` station entries, initializes hash buckets and free queues, and sets association/authentication timeout defaults.
- `rtw_stainfo_offset()` and `rtw_get_stainfo_by_offset()` translate between station pointers and offsets inside the allocated pool.
- `_rtw_free_sta_priv()` deletes reorder timers for all hashed stations and frees the allocated pool.
- `rtw_alloc_stainfo()` removes a station from the free list, initializes it, inserts it into `sta_hash[wifi_mac_hash(hwaddr)]`, initializes reorder controls for 16 TIDs, and allocates a MAC ID.
- `rtw_free_stainfo()` tears down a station: clears linked state, drains sleeping and per-AC TX queues, removes hash/auth entries, deletes timers, frees pending reorder frames, updates ODM, releases MAC ID, clears TIM/dormant bitmaps, and returns the entry to the free list.
- `rtw_free_all_stainfo()` frees all hashed stations except the broadcast/multicast station.
- `rtw_get_stainfo()` performs hash lookup and maps multicast addresses to the broadcast address.
- `rtw_init_bcmc_stainfo()` and `rtw_get_bcmc_stainfo()` create/find the broadcast/multicast pseudo-station.
- `rtw_access_ctrl()` evaluates accept/deny ACL mode against `struct wlan_acl_pool`.

## Control Flow

Initialization allocates the station pool with four bytes of alignment slack, aligns `pstainfo_buf`, initializes queue locks and hash buckets, and places every `sta_info` on `free_sta_queue`. Each station gets clean embedded list heads and per-station TX/RX substructures before entering the pool.

Allocation holds `sta_hash_lock` while removing from the free queue, resetting the entry, setting the adapter pointer and hardware address, hashing by MAC, and linking into the hash list. It initializes duplicate-detection RX sequence numbers to `0xffff`, sets the ADD BA retry timer, configures 16 receive reorder controls and timers, initializes RSSI placeholders, drops the hash lock, and then allocates a hardware MAC ID.

Freeing a station first clears link state and drains all transmit queues under the transmit lock. It decrements per-AC pending counters, removes the station from the hash list, deletes ADD BA and reorder timers, returns pending reorder frames to the receive free queue, informs ODM for non-AP station state, releases MAC ID, removes auth-list membership, clears AP power-save/TIM state, clears AID mapping, and puts the entry back onto `free_sta_queue`.

Global free builds a temporary list of non-broadcast stations under the hash lock, then calls `rtw_free_stainfo()` outside that traversal. Lookup hashes the requested address, canonicalizes multicast to all-ones broadcast, and scans the selected bucket under `sta_hash_lock`.

ACL control walks `acl_node_q` under its queue lock, records whether a valid node matches the MAC, then applies mode `1` as deny-list and mode `2` as accept-list.

## Dependencies

The file depends on `drv_types.h` for station, adapter, queue, MLME, receive reorder, and transmit structures. It calls transmit cleanup from `rtw_xmit.c`, receive-frame freeing from the RX path, MAC ID helpers from WLAN utilities or transmit utilities, ODM notifications through HAL, timer handlers such as `addba_timer_hdl` and `rtw_reordering_ctrl_timeout_handler`, and list/hash primitives from the kernel.

Locking is split between `sta_hash_lock`, per-station locks, per-queue locks, `xmit_priv.lock`, `auth_list_lock`, and reorder queue locks. Callers need to respect these ownership boundaries because station objects are reused from a fixed pool rather than dynamically allocated per peer.

## Integration Points

- `rtw_xmit.c` uses `rtw_get_stainfo()` and `rtw_get_bcmc_stainfo()` to classify packets, select per-station queues, and handle AP power-save delivery.
- `rtw_security.c` uses station lookup for unicast TKIP/CCMP keys.
- WLAN association logic populates station flags, AID slots, and auth/asoc lists that this file initializes and tears down.
- Receive reorder logic stores per-TID reorder state and pending frames in each `sta_info`.
- HAL/ODM receives station presence changes via `rtw_hal_set_odm_var(..., HAL_ODM_STA_INFO, ...)`.

## Risks

- Station entries are recycled aggressively; callers that keep stale `sta_info *` pointers after free can observe a different peer.
- `rtw_alloc_stainfo()` increments `asoc_sta_count` while allocating, and `rtw_free_stainfo()` decrements it during free; mismatched error paths or duplicate frees could corrupt association counts.
- Some free-list operations use `sta_hash_lock` rather than the free queue lock, reflecting driver-local locking assumptions. Cross-file changes to queue locking could introduce races.
- `rtw_free_stainfo()` performs extensive cleanup across TX, RX, HAL, auth, TIM, and AID state; missing one integration point can leave queued frames, timers, or bitmap bits behind.
- `kfree_all_stainfo()` currently only walks the free list and does not release per-station resources itself, so its name is stronger than its behavior.
- ACL mode logic is simple and defaults to allow; invalid mode values will permit access.

## Test/Build Signals

Build signals include successful compilation with timer API, list, spinlock, and staging rtl8723bs structures in sync. Warnings around inline declarations, pointer arithmetic on the aligned station pool, or timer deletion paths should be investigated.

Runtime signals include successful association/disassociation loops, AP-mode client churn, broadcast/multicast station initialization, no transmit queue leaks after disconnect, reorder timer cleanup without use-after-free, stable MAC ID allocation/release, and ACL accept/deny behavior for matching and non-matching MAC addresses.
