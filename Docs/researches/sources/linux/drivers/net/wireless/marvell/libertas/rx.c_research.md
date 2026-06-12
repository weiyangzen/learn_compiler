# Research: sources/linux/drivers/net/wireless/marvell/libertas/rx.c

## Purpose
`rx.c` converts firmware RX uploads into Linux network packets. It handles normal Ethernet-style RX, monitor-mode 802.11 RX with radiotap, mesh device selection, statistics, and SKB delivery to the network stack.

## Important APIs/data structures
The exported API is `lbs_process_rxed_packet`. Internal wire helpers include `struct eth803hdr`, `struct rfc1042hdr`, `struct rxpackethdr`, and `struct rx80211packethdr`. `convert_mv_rate_to_radiotap` maps firmware rate indices to 500 Kb/s radiotap units.

## Control flow
`lbs_process_rxed_packet` checks monitor mode first. Normal mode interprets the leading `rxpd`, locates the firmware packet via `pkt_ptr`, switches to mesh netdevice when descriptor fields indicate mesh traffic, validates length, converts RFC1042 LLC/SNAP frames into Ethernet II when applicable, strips firmware headers, updates current rate and netdevice RX stats, sets protocol with `eth_type_trans`, and calls `netif_rx`.

Monitor mode strips `rxpd`, builds an `rx_radiotap_hdr` from rate and signal fields, expands headroom if needed, prepends radiotap, updates stats, and injects the packet upward.

## Dependencies
The file depends on Linux SKB/netdevice APIs, cfg80211 interface type, Ethernet helpers, and local `defs.h`, `host.h`, `radiotap.h`, `decl.h`, `dev.h`, and `mesh.h`.

## Integration points
Bus transports call `lbs_process_rxed_packet` after building an SKB from firmware uploads. `mesh.c` influences device selection through `lbs_mesh_set_dev`. `main.c` exposes `lbs_fw_index_to_data_rate`, which updates `priv->cur_rate`.

## Risks
RX parsing is offset-sensitive: `rxpd->pkt_ptr`, LLC/SNAP conversion, and SKB pulls must match firmware layout. Length validation only checks a minimum before some pointer calculations, so changes should preserve ordering carefully. Monitor mode requires enough headroom or successful `pskb_expand_head`.

## Test/build signals
Build signal is `EXPORT_SYMBOL_GPL(lbs_process_rxed_packet)` for transports. Runtime signals include increasing RX stats, successful Ethernet II conversion for RFC1042 frames, mesh packets appearing on `msh%d`, and monitor-mode packets with radiotap headers.
