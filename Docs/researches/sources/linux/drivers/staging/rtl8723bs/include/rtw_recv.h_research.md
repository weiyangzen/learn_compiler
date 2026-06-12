# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_recv.h

## Purpose
Defines the generic receive data path: receive buffers, receive frames, packet attributes, PHY info, reorder control, RX private state, queue helpers, and frame buffer manipulation helpers.

## Important APIs/Data Structures
Constants define receive buffer/frame counts, alignment, descriptor size, reorder wait time, and SNAP/LLC sizes. Structures include `recv_reorder_ctrl`, `stainfo_rxcache`, `signal_stat`, `phy_info`, `rx_pkt_attrib`, `recv_stat`, `recv_priv`, `sta_recv_priv`, `recv_buf`, `recv_frame_hdr`, and `union recv_frame`. APIs allocate/free/enqueue receive frames and buffers, free pending software-decrypt frames, handle reorder timeout, init/free receive private state, receive entry, initialize station receive state, and dispatch management frames. Inline helpers manipulate frame data pointers and convert signal percentage to dBm.

## Control Flow
Bus receive code fills `recv_buf`, descriptor parsing creates/populates `recv_frame` and `rx_pkt_attrib`, reorder/defrag/security paths process it, management frames go to `mgt_dispatcher`, and data frames eventually reach netdev receive. Signal stats are sampled with a timer.

## Dependencies
Uses `struct __queue`, `sk_buff`, `timer_list`, `tasklet_struct`, `ieee80211_snap_hdr`, `adapter`, and `sta_info`.

## Integration Points
Receives chip-specific descriptor data from `rtl8723b_recv.h`/`rtl8723b_xmit.h`, station reorder state from `sta_info.h`, security decrypt functions from `rtw_security.h`, and MLME management dispatch from `rtw_mlme_ext.h`.

## Risks
Pointer arithmetic helpers must maintain `rx_data <= rx_tail <= rx_end`. Reorder queues and timers are concurrency-sensitive. The header shows duplicate `pskb` fields in `struct recv_buf`, which may be intentional legacy duplication or a maintenance hazard. Packet attributes drive security and QoS handling.

## Test/Build Signals
Runtime signals include RX packet delivery, no frame/buffer leaks, correct reorder timeout behavior, accurate CRC/ICV accounting, management frame dispatch, and plausible signal statistics.
