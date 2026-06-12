# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00mac.c

## Purpose
`rt2x00mac.c` is the generic mac80211 callback layer for rt2x00 devices. It translates mac80211 operations into rt2x00 library actions for transmit, start/stop, interface lifetime, filter programming, key installation, scanning, BSS changes, queue parameters, rfkill, flush, antenna control, ring reporting, and pending-TX checks.

## Important APIs/Data Structures
- `rt2x00mac_tx()` is the main TX callback. It selects a `struct data_queue`, optionally creates a software RTS/CTS or CTS-to-self frame, and submits the skb through `rt2x00queue_write_tx_frame()`.
- `rt2x00mac_start()`, `rt2x00mac_stop()`, and `rt2x00mac_reconfig_complete()` bridge mac80211 lifecycle events to `rt2x00lib_start()`, `rt2x00lib_stop()`, and reset-state bookkeeping.
- `rt2x00mac_add_interface()` and `rt2x00mac_remove_interface()` manage `struct rt2x00_intf`, beacon queue entry assignment, AP/STA interface counters, and address programming.
- `rt2x00mac_config()`, `rt2x00mac_configure_filter()`, `rt2x00mac_bss_info_changed()`, and `rt2x00mac_conf_tx()` adapt mac80211 configuration structures to rt2x00lib and per-queue fields.
- Under `CONFIG_RT2X00_LIB_CRYPTO`, `rt2x00mac_set_key()` builds `struct rt2x00lib_crypto` from `struct ieee80211_key_conf`, station private WCID state, cipher mapping, and key material.

## Control Flow
TX starts by checking `DEVICE_STATE_PRESENT`, mapping mac80211 queue ids to rt2x00 queues, handling ATIM redirection, and reserving room for software-generated protection frames when hardware lacks `set_rts_threshold`. TX failures free the skb through mac80211. Device configuration stops the RX queue, takes `conf_mutex`, applies config and antenna defaults, then restarts RX. Interface add claims an unused beacon entry and programs MAC state; removal releases that entry and clears addresses. BSS changes update BSSID, beacon enablement, association counters, LEDs, and ERP-related hardware state. Flush sets `DEVICE_STATE_FLUSHING`, drains all TX queues, and clears the flag.

## Dependencies
The file depends on `rt2x00.h` and `rt2x00lib.h` for device state, queue helpers, crypto helpers, LED/link helpers, and library callbacks. It depends heavily on mac80211 structures and helpers such as `ieee80211_tx_info`, `ieee80211_beacon_get()`, `ieee80211_iterate_active_interfaces_atomic()`, `wiphy_rfkill_set_hw_state()`, and BSS/ERP change flags.

## Integration Points
Chip drivers install these functions in their `struct ieee80211_ops`, often overriding only chip-specific callbacks such as `conf_tx` or `get_tsf`. The queue layer consumes skbs and descriptors produced here, while chip-specific `rt2x00lib_ops` implement register effects for filters, interfaces, ERP, keys, antennas, queue starts, and queue flushes.

## Risks
TX queue threshold and pause handling is race-sensitive because mac80211 queues can only be stopped safely inside the TX path. Beacon entry assignment is shared with interface state and must remain balanced on add/remove. `rt2x00mac_set_key()` rejects MFP, IBSS group keys, unsupported ciphers, and USB TKIP; relaxing these checks could break decryption or security semantics. BSS association counters and beaconing counters can underflow if mac80211 change notifications are mishandled.

## Test/Build Signals
Build coverage should include `CONFIG_RT2X00_LIB_CRYPTO` enabled and disabled, since `set_key` exists only behind that option. Runtime signals include successful mac80211 registration, TX without invalid-queue errors, beacon start/stop across AP interfaces, filter updates in monitor/AP/STA modes, rfkill polling updates, and flushes that do not leave pending TX frames.
