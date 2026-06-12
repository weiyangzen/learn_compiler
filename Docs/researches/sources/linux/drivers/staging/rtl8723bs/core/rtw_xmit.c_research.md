# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_xmit.c

## Purpose

`rtw_xmit.c` implements the rtl8723bs transmit path. It initializes transmit frame and buffer pools, extracts packet attributes from Ethernet skbs, selects stations and queues, builds 802.11 headers, coalesces Ethernet payloads into WLAN MPDUs, appends TKIP MICs, applies software encryption, tracks transmit statistics, manages per-AC and hardware queues, handles AP power-save buffering, and provides synchronous transmit completion helpers.

The file is the primary bridge between the network stack's `sk_buff` packets and the driver/HAL transmit engine.

## Important APIs/Data Structures

- Initialization/free: `_rtw_init_sta_xmit_priv()`, `_rtw_init_xmit_priv()`, and `_rtw_free_xmit_priv()` set up per-station queues, global pending queues, frame pools, xmit buffers, extension frames, completions, semaphores, tasklets, and counters.
- Attribute setup: `update_attrib()`, `update_attrib_sec_info()`, `update_attrib_phy_info()`, `update_attrib_vcs_info()`, `set_qos()`, and `qos_acm()` populate `struct pkt_attrib`.
- Frame construction: `rtw_make_wlanhdr()`, `rtw_xmitframe_coalesce()`, `rtw_mgmt_xmitframe_coalesce()`, and `rtw_put_snap()` build data/management WLAN frames and LLC/SNAP headers.
- Security transmit hooks: `xmitframe_addmic()` uses TKIP MIC helpers, and `xmitframe_swencrypt()` calls WEP/TKIP/AES routines from `rtw_security.c`.
- Queueing: `rtw_xmitframe_enqueue()`, `rtw_get_sta_pending()`, `rtw_xmit_classifier()`, `rtw_alloc_hwxmits()`, `rtw_init_hwxmits()`, `rtw_get_ff_hwaddr()`, and `rtw_xmit()` manage software queue selection and HAL submission.
- Pool management: `rtw_alloc_xmitbuf_ext()`, `rtw_free_xmitbuf_ext()`, `rtw_alloc_xmitbuf()`, `rtw_free_xmitbuf()`, `rtw_alloc_xmitframe()`, `rtw_alloc_xmitframe_ext()`, `rtw_alloc_xmitframe_once()`, `rtw_free_xmitframe()`, and `rtw_free_xmitframe_queue()`.
- AP power save: `xmitframe_enqueue_for_sleeping_sta()`, `stop_sta_xmit()`, `wakeup_sta_to_xmit()`, and `xmit_delivery_enabled_frames()` buffer and release frames based on TIM/U-APSD state.
- Pending buffers and thread helpers: `enqueue_pending_xmitbuf()`, `dequeue_pending_xmitbuf()`, `dequeue_pending_xmitbuf_under_survey()`, `check_pending_xmitbuf()`, `rtw_xmit_thread()`, `rtw_sctx_*()`, `rtw_ack_tx_wait()`, and `rtw_ack_tx_done()`.

## Control Flow

Transmit starts at `rtw_xmit()`. It allocates an `xmit_frame`, parses the skb through `update_attrib()`, stores the skb pointer, sets `qsel`, checks whether AP power-save buffering should capture the frame, and otherwise submits the frame to `rtw_hal_xmit()`. The HAL returns whether the frame was handled immediately or queued.

`update_attrib()` reads the Ethernet header, derives receiver/transmitter addresses based on station/AP/ad-hoc mode, identifies IP/DHCP/ICMP/EAPOL traffic, blocks scans or exits low power for special packets, looks up the destination `sta_info`, rejects unlinked peers, selects security parameters while holding the station lock, updates physical transmit flags, and parses QoS priority when enabled.

`rtw_xmitframe_coalesce()` builds one or more MPDUs in the xmit buffer. It writes the WLAN header, skips the Ethernet header, inserts IV and LLC/SNAP fields, copies payload in fragmentation-sized chunks, reserves/writes ICV space for software encryption, tracks `nr_frags` and `last_txcmdsz`, appends TKIP MIC if needed, encrypts in software if requested, and updates VCS/protection for unicast frames.

Queue classification maps user priority to BK/BE/VI/VO service queues and hardware queue accounting. `rtw_xmit_classifier()` validates that the station pointer captured in attributes still matches current station lookup before adding the frame to per-station pending queues.

AP power-save logic diverts unicast frames for sleeping stations and multicast/broadcast frames when any station is dozing. It updates per-AID `tim_bitmap` and `sta_dz_bitmap`, refreshes the TIM IE in beacons when necessary, and later releases frames on wake or U-APSD delivery triggers.

## Dependencies

The file depends on `drv_types.h` through included headers and on many driver subsystems: station management, MLME state, security state, HAL transmit/resource callbacks, RX/TX queue structures, OS xmit resource allocation/free, low-power control work commands, beacon update commands, and kernel skb/list/spinlock/completion primitives.

It calls security helpers from `rtw_security.c`, station lookup/free helpers from `rtw_sta_mgt.c`, WMM/ACM/protection data from `rtw_wlan_util.c`, and HAL functions such as `rtw_hal_xmit()`, `rtw_hal_xmitframe_enqueue()`, and hardware resource allocation wrappers.

## Integration Points

- Network stack ingress to the driver enters through `rtw_xmit()` with an skb.
- Station lifetime and per-station queues are shared with `rtw_sta_mgt.c`; station free paths call back into `rtw_free_xmitframe_queue()`.
- Security attributes and software encryption integrate with `rtw_security.c`.
- MLME state controls address layout, QoS, low-power wakeups, association checks, AP power-save buffering, and beacon TIM updates.
- HAL owns final descriptor filling and hardware submission after coalescing and queue selection.
- Management-frame transmit with BIP/802.11w uses `rtw_mgmt_xmitframe_coalesce()`.

## Risks

- Attribute parsing reads protocol-specific bytes from the skb; short or non-linear skb handling depends on `_rtw_pktfile_read()` returning errors consistently.
- Many buffer offsets are derived from `hdrlen`, `iv_len`, `icv_len`, `pktlen`, and fragmentation length; incorrect attributes can corrupt the xmit buffer.
- Queue accounting is manually maintained across per-station queues and hardware queue `accnt`; missed decrements during power-save moves or station free can skew scheduling.
- `rtw_xmit_classifier()` and `xmitframe_enqueue_for_sleeping_sta()` deliberately revalidate `pattrib->psta` against station lookup; races with station free/reallocation remain sensitive.
- AP power-save state uses bitmaps indexed by AID. Invalid or stale AIDs can update the wrong TIM bits.
- Software TKIP MIC/encryption is performed after frame coalescing, so failures must free or drop frames cleanly to avoid transmitting unprotected data.

## Test/Build Signals

Build signals include successful compilation with the current skb, timer, tasklet, completion, and HAL callback APIs. Warnings around pointer alignment, skb reads, or queue/list manipulation deserve review.

Runtime signals include successful unicast/multicast data transmission in station and AP modes, DHCP/EAPOL/ARP delivery during association, correct QoS AC mapping, fragmentation with WEP/TKIP/CCMP, no leaks in frame/buffer free counts after stress, AP TIM updates for sleeping clients, U-APSD delivery behavior, and expected return codes from `rtw_xmit()` for immediate submit versus queued frames.
