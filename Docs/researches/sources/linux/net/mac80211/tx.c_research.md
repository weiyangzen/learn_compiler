# Research: sources/linux/net/mac80211/tx.c

## Purpose

`tx.c` implements the mac80211 transmit path and driver-facing frame generation helpers. It converts Ethernet and injected radiotap frames into 802.11 frames, runs transmit handlers for association checks, power-save buffering, key selection, rate control, sequence numbering, fragmentation, statistics, and software encryption, then either queues frames through mac80211 TXQs/FQ-CoDel or hands them directly to `drv_tx()`. The file also builds beacon/probe/nullfunc/PS-Poll/RTS/CTS templates and exposes TXQ scheduling and dequeue helpers used by drivers.

## Important APIs and Data Structures

- Entry points from netdev: `ieee80211_subif_start_xmit()`, `__ieee80211_subif_start_xmit()`, `ieee80211_subif_start_xmit_8023()`, and `ieee80211_monitor_start_xmit()`.
- Core internal path: `ieee80211_build_hdr()`, `ieee80211_xmit()`, `ieee80211_tx()`, `ieee80211_tx_prepare()`, `invoke_tx_handlers_early()`, `invoke_tx_handlers_late()`, `__ieee80211_tx()`, and `ieee80211_tx_frags()`.
- TX handler state is carried in `struct ieee80211_tx_data`, while per-packet control lives in `struct ieee80211_tx_info` via `IEEE80211_SKB_CB(skb)`.
- Station, interface, and device context comes from `struct sta_info`, `struct ieee80211_sub_if_data`, `struct ieee80211_local`, `struct ieee80211_vif`, and per-link `struct ieee80211_link_data`.
- Queueing uses `struct txq_info`, `struct ieee80211_txq`, `struct fq`, `struct fq_tin`, `struct fq_flow`, CoDel `struct codel_vars`, and active TXQ lists per access category.
- Fast transmit uses cached `struct ieee80211_fast_tx` built by `ieee80211_check_fast_xmit()` and consumed by `ieee80211_xmit_fast()` / `__ieee80211_xmit_fast()`.
- Power-save buffering uses per-interface `struct ps_data` broadcast queues, per-station `ps_tx_buf[]`, `local->total_ps_buffered`, TIM bitmaps, and DTIM state.
- Exported driver APIs include `ieee80211_tx_prepare_skb()`, `ieee80211_tx_dequeue()`, `ieee80211_next_txq()`, `__ieee80211_schedule_txq()`, `ieee80211_txq_airtime_check()`, `ieee80211_txq_may_transmit()`, `ieee80211_txq_schedule_start()`, beacon template getters, control frame builders, buffered broadcast retrieval, TID reservation helpers, and `ieee80211_encrypt_tx_skb()`.

## Control Flow

Normal 802.3 TX starts in `ieee80211_subif_start_xmit()`. Multicast frames may be converted to per-station unicast for AP/AP-VLAN, duplicated across active MLO links, or sent normally. `__ieee80211_subif_start_xmit()` validates interface state, updates socket pacing, looks up the receiver station, selects an AC queue, optionally uses mesh or station fast-xmit, fixes checksum/GSO constraints, converts the Ethernet header with `ieee80211_build_hdr()`, updates software netdev statistics, and calls `ieee80211_xmit()`.

`ieee80211_xmit()` ensures headroom/tailroom for encryption and driver headroom, handles mesh next-hop resolution and QoS header setup, then enters `ieee80211_tx()`. Preparation resolves the `sta_info`, handles A-MPDU startup/pending queues, sets unicast/no-ack/fragmentation flags, and clears PS filters. Early handlers wake dynamic PS, reject invalid association/off-channel traffic, buffer PS frames, mark control-port traffic, and select encryption keys. If an intermediate TXQ exists, the packet is enqueued and later finished by `ieee80211_tx_dequeue()`; otherwise late handlers immediately perform rate control, Michael MIC, sequence numbering, fragmentation, stats, encryption, and duration calculation before `__ieee80211_tx()` passes fragments to the driver.

The TXQ path is split: enqueue classifies frames into per-TXQ FQ-CoDel flows or a management fragment queue, schedules the TXQ, and wakes the driver. `ieee80211_tx_dequeue()` checks queue stops and airtime limits, dequeues fragments or FQ packets, revalidates authorization and key state, finishes fast-xmit or late handlers, linearizes unsupported frag lists, assigns final `vif`, and returns one skb to the driver. `ieee80211_next_txq()`, `ieee80211_txq_may_transmit()`, and `ieee80211_txq_schedule_start()` implement deficit/airtime-aware scheduling.

Monitor injection parses radiotap in `ieee80211_parse_tx_radiotap()`, including requested no-ack/no-seq/no-reorder flags, antenna masks, retries, legacy/MCS/VHT rates, FCS trimming, WEP and fragmentation flags. `ieee80211_monitor_start_xmit()` strips the radiotap header after validation and channels/regulatory checks, selects a real interface if possible, and feeds the normal 802.11 xmit path.

Beacon/template generation flows through `__ieee80211_beacon_get()`. AP, IBSS, and mesh branches fetch RCU-protected beacon data, update countdown offsets when needed, append TIM/DTIM state, MBSSID/RNR/EMA data, S1G short/long beacon variants, optional beacon protection, then finish `ieee80211_tx_info` rate/flags/link metadata. Related helpers build probe responses, FILS discovery, unsolicited broadcast probe responses, PS-Poll, nullfunc, probe request, RTS, CTS-to-self, and retrieve buffered broadcast/multicast frames after DTIM.

## Dependencies

- Linux networking primitives: `sk_buff`, netdev TX status, GSO/checksum helpers, VLAN/Ethernet headers, IDR, timers, tasklets, RCU, spinlocks, atomics, static keys, and exported symbols.
- mac80211 internal headers and subsystems: `ieee80211_i.h`, `driver-ops.h`, `led.h`, `mesh.h`, `wep.h`, `wpa.h`, `wme.h`, and `rate.h`.
- Crypto helpers: WEP, TKIP, CCMP, GCMP, AES-CMAC, AES-GMAC, BIP, and key flags such as hardware-uploaded, tainted, software management TX, IV/MMIC generation.
- Rate control and duration helpers: `rate_control_get_rate()`, supported-band bitrate tables, MCS/VHT flags, RTS/CTS duration helpers, and BSS basic rate masks.
- Queueing libraries: `net/fq_impl.h`, `net/codel.h`, and `net/codel_impl.h`.
- cfg80211 regulatory/channel interfaces for injected monitor traffic and beacon templates.

## Integration Points

- Driver TX integration happens through `drv_tx()` for immediate/pending paths and through exported TXQ APIs for pull-based drivers.
- Firmware/hardware capability flags control behavior heavily: `SUPPORTS_PS`, `SUPPORTS_DYNAMIC_PS`, `HOST_BROADCAST_PS_BUFFERING`, `QUEUE_CONTROL`, `HAS_RATE_CONTROL`, `SUPPORTS_TX_FRAG`, `AMPDU_AGGREGATION`, `SUPPORT_FAST_XMIT`, `TX_AMSDU`, `TX_FRAG_LIST`, `STA_MMPDU_TXQ`, `BUFF_MMPDU_TXQ`, `BEACON_TX_STATUS`, and 802.3 encapsulation offload.
- Station management integrates through association/authorization flags, PS flags, TDLS state, A-MPDU session state, fast-xmit cache invalidation, per-TID sequence counters, and airtime/AQL accounting.
- Interface-mode logic is central: AP, AP-VLAN, station, TDLS, mesh, IBSS, OCB, NAN data, monitor, and MLO/MLD links each affect header addresses, link IDs, channel/band selection, multicast handling, and queue choice.
- Power-save integration updates TIM state, DTIM broadcast buffers, per-station PS queues, cleanup timers, and beacon TIM elements.
- Userspace-visible APIs are indirectly connected through nl80211/cfg80211 control-port TX, monitor injection, TX status cookies, and beacon/probe template retrieval by drivers.

## Risks

- The file relies on strict locking context: RCU is required around many station/link/beacon lookups; TXQ/FQ state uses bottom-half spinlocks; pending queues use IRQ-safe locking; TID reservation asserts wiphy lock. Misusing these APIs can introduce races or deadlocks.
- Fast-xmit caches assumptions about station authorization, PS state, keys, fragmentation, interface mode, and headers. Any new condition added to the slow path must also invalidate or rebuild `sta->fast_tx`.
- Key selection/encryption has security-sensitive edge cases: tainted keys, management frame protection, group privacy action frames, control-port no-encrypt behavior, hardware/software key split, and fallback drops for encrypted stations without keys.
- Queue stop/pending behavior is subtle. Returning false from lower TX functions means queued for later, not hard failure; off-channel frames are dropped under some queue-stop reasons instead of pending.
- MLO link selection and multicast sequence handling are easy to regress because link IDs may be unspecified, per-link, or MLD-wide depending on address source and interface mode.
- Fragmentation, A-MSDU aggregation, and GSO/checksum handling interact with driver feature flags and SKB layout. Incorrect headroom, tailroom, frag-list, or sequence handling can corrupt frames or break NAV expectations.
- Beacon/TIM updates run in timing-sensitive paths and sometimes inside locked TIM update sections; countdown updates can lag behind hardware beacon pulls.

## Test and Build Signals

- This file is kernel C and should be validated by building mac80211 with relevant configs, including mesh, debugfs, monitor injection, AP, STA, MLO, and 802.3 encapsulation support where available.
- Compile coverage should exercise exported symbols and conditional blocks such as `CONFIG_MAC80211_MESH`, `CONFIG_MAC80211_DEBUGFS`, and verbose debug.
- Runtime signals include successful netdev TX in AP/STA/mesh/IBSS/monitor modes, no WARNs from queue index, fragmentation, missing links, beacon countdown offsets, or invalid link IDs.
- Functional tests should cover control-port EAPOL/preauth TX, radiotap injection rates/flags, PS buffering and DTIM release, TXQ dequeue under queue stop/wake, AQL/airtime scheduling, fast-xmit invalidation after key/PS/authorization changes, A-MPDU setup/teardown, A-MSDU aggregation limits, MLO multicast duplication, and beacon template/TIM offsets.
- There are no standalone unit tests in this source file; confidence comes from kernel build, mac80211/cfg80211 integration tests, wireless driver smoke tests, and packet capture validation of generated 802.11 headers.
