# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_recv.c

## Purpose

`rtw_recv.c` implements the core RTL8723BS receive pipeline above the bus/HAL RX descriptor layer. It owns receive-frame pool allocation, queue manipulation, decryption and MIC checks, 802.11 frame validation, management/control/data routing, defragmentation, 802.11-to-Ethernet conversion, A-MSDU splitting, A-MPDU reorder buffering, AP-mode forwarding, packet indication to the network stack, and signal-stat smoothing.

The file is the bridge between hardware-delivered `union recv_frame` objects and either MLME management handling or Linux `sk_buff` delivery.

## Important APIs and Data Structures

- `struct recv_priv` owns the receive frame pool, free queue, pending queue, unicast software-decrypt pending queue, RX counters, signal stats, and signal-stat timer.
- `union recv_frame` and its `recv_frame_hdr` carry RX data pointers, `sk_buff` ownership, parsed `rx_pkt_attrib`, associated `sta_info`, and reorder-control pointer.
- `struct sta_recv_priv` contains per-station receive lock, defragmentation queue, and duplicate-sequence cache.
- Queue helpers include `_rtw_alloc_recvframe()`, `rtw_alloc_recvframe()`, `rtw_free_recvframe()`, `_rtw_enqueue_recvframe()`, `rtw_enqueue_recvframe()`, `rtw_free_recvframe_queue()`, `rtw_enqueue_recvbuf()`, and `rtw_dequeue_recvbuf()`.
- Security helpers in this file include `recvframe_chkmic()`, `decryptor()`, `portctrl()`, `recv_decache()`, and `validate_80211w_mgmt()`.
- Frame validation paths are split into `validate_recv_mgnt_frame()`, `validate_recv_ctrl_frame()`, `validate_recv_data_frame()`, and `validate_recv_frame()`.
- Data-direction validators include `sta2sta_data_frame()`, `ap2sta_data_frame()`, and `sta2ap_data_frame()`.
- Indication and aggregation helpers include `wlanhdr_to_ethhdr()`, `amsdu_to_msdu()`, `rtw_recv_indicate_pkt()`, `rtw_recv_indicatepkt()`, `recv_indicatepkt_reorder()`, and `rtw_reordering_ctrl_timeout_handler()`.
- Public entry point: `rtw_recv_entry()` invokes the complete receive function for a single prepared receive frame.

## Control Flow

Initialization starts with `_rtw_init_recv_priv()`. It initializes queues and locks, allocates an aligned array of `NR_RECVFRAME` receive frames, links them onto `free_recv_queue`, initializes HAL receive private state, sets up `signal_stat_timer`, and starts signal-stat sampling. `_rtw_free_recv_priv()` drains pending software-decrypt frames, frees attached skbs, releases the frame pool, and calls HAL receive cleanup.

The main RX entry is `rtw_recv_entry()`, which gets the adapter from the frame header, calls `recv_func()`, and increments `rx_pkts` on success. `recv_func()` first drains `uc_swdec_pending_queue` when TKIP keys have become usable. It then calls `recv_func_prehandle()` for frame control parsing and validation. Valid data frames continue to posthandling immediately unless station-mode unicast encrypted frames must wait for a TKIP key; those are queued to `uc_swdec_pending_queue` with starvation protection when the free frame count drops.

`validate_recv_frame()` parses frame type, subtype, DS bits, sequence/fragment, power-save, more-fragment, more-data, privacy, and order bits. Management frames go through 802.11w validation, defragmentation, stats, and `mgt_dispatcher()` in `rtw_mlme_ext.c`, then return `_FAIL` so they are not indicated as data. Control frames are limited mainly to PS-Poll handling for AP-mode sleeping stations. Data frames are routed by ToDS/FromDS through station, AP, ad-hoc, or MP validation functions; these populate source/destination/BSSID/RA/TA, find the station object, handle AP sleep/WMM power-save triggers, reject duplicates, and derive encryption/IV/ICV metadata.

`recv_func_posthandle()` handles accepted data frames. It decrypts in software when hardware did not or when software decryption is requested, defragments fragmented frames, applies 802.1X port control, updates RX counters and LPS traffic checks, then calls `process_recv_indicatepkts()`.

For non-HT operation, `process_recv_indicatepkts()` converts the WLAN header to Ethernet with `wlanhdr_to_ethhdr()` and indicates the skb. For HT operation, `recv_indicatepkt_reorder()` handles conversion, A-MSDU special cases, reorder-window checks, sorted insertion into the per-TID pending queue, in-order indication, and reorder timer scheduling. `rtw_reordering_ctrl_timeout_handler()` forces indication when missing sequence numbers hold the window open too long.

Indication eventually reaches `rtw_recv_indicate_pkt()`. In AP mode it may forward frames back into the transmit path for associated destinations or clone multicast frames before local delivery. Otherwise it sets protocol/device/checksum fields and calls `rtw_netif_rx()`. A-MSDU frames are split into subframe skbs by `amsdu_to_msdu()` before indication.

Signal smoothing is timer-driven by `rtw_signal_stat_timer_hdl()`. It either applies debug override values or averages sampled signal strength/quality into `recv_priv.signal_strength`, `rssi`, and `signal_qual`, then rearms the timer.

## Dependencies

The file depends on `drv_types.h`, `rtw_recv.h`, cfg80211, Linux jiffies/skbuff helpers, unaligned access helpers, and driver-private security, MLME, station, transmit, and HAL utilities.

Important external dependencies include WEP/TKIP/AES decrypt and MIC helpers, `cfg80211_michael_mic_failure()`, `rtw_BIP_verify()`, `mgt_dispatcher()`, `issue_deauth()`, `issue_qos_nulldata()`, `issue_nulldata_in_interrupt()`, station lookup helpers, AP sleep-queue helpers, `_rtw_xmit_entry()`, `rtw_hal_xmitframe_enqueue()`, `update_beacon()`, `rtw_netif_rx()`, reorder timer helpers, signal conversion helpers, and MLME state predicates.

## Integration Points

- Receives frames that lower HAL/bus code has already wrapped in `union recv_frame` and populated with RX descriptor attributes and skb backing storage.
- Dispatches management frames into `rtw_mlme_ext.c` via `mgt_dispatcher()`.
- Calls MLME extension frame issuers for deauth responses, null-data responses to PS-Poll, QoS null EOSP frames, and SA Query requests from 802.11w validation.
- Feeds power control indirectly through `count_rx_stats()`, which calls `traffic_check_for_leave_lps()` when RX traffic should leave LPS.
- Integrates with AP transmit buffering by waking sleeping stations, delivering buffered frames, updating TIM in beacons, and forwarding intra-BSS frames through the TX path.
- Integrates with security state through group/pairwise key selection, 802.1X port blocking, TKIP MIC countermeasures, software decrypt pending queues, and BIP verification.

## Risks

- Manual frame parsing and pointer adjustment are extensive. Correctness depends on descriptor-provided lengths and on validation happening before each offset is used.
- Some lock comments are stale or commented out in defrag and reorder helpers; current behavior relies on surrounding context and selected spinlocks being sufficient.
- `recv_func_posthandle()` increments `rx_drop` at its exit label even after successful processing, which may make drop counters misleading.
- Software-decrypt pending behavior for TKIP can retain frames until key installation; starvation handling helps, but queue growth and ordering remain sensitive.
- AP-mode forwarding clones multicast frames and may consume the original skb through TX path; ownership handling must remain exact to avoid leaks or double frees.
- 802.11w management protection rewrites encrypted management frame buffers after decryption and allocates temporary data in atomic context; allocation failure drops the frame.
- Reorder-window logic must handle sequence wraparound, duplicate insertion, timer forced indication, and A-MSDU/A-MPDU interaction; small changes can cause packet loss or reordering regressions.

## Test and Build Signals

- Build signal: this file must compile with driver-private `union recv_frame`, `rx_pkt_attrib`, station, queue, security, MLME, and HAL definitions, plus kernel networking and cfg80211 headers.
- RX smoke signals include management frame dispatch, successful data indication to the network stack, AP intra-BSS forwarding, multicast clone delivery, and accurate free-frame recycling.
- Security signals include WEP/TKIP/AES software decrypt, TKIP MIC failure reporting/countermeasure activation, EAPOL pass-through while 802.1X blocked, group-key pending handling, and 802.11w deauth/disassoc/action protection.
- Aggregation signals include fragmented frame reassembly, duplicate sequence drops, A-MSDU subframe delivery, A-MPDU reorder buffering, timeout forced indication, and DELBA/ADDBA integration with reorder-control state.
- Power-save signals include AP PS-Poll handling, WMM U-APSD trigger handling, TIM/beacon update when sleep queues drain, and RX traffic causing LPS leave decisions.
