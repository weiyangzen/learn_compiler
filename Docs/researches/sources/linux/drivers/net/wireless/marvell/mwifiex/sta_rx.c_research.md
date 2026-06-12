# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_rx.c

## Purpose
`sta_rx.c` handles station-mode receive data buffers. It validates firmware RX descriptors, handles management packets, reconstructs Ethernet frames from firmware-provided 802.2/LLC/SNAP layouts, applies 11n/TDLS reorder decisions, records receive-rate history, and passes accepted packets to the kernel network stack.

## Important APIs/Data Structures
The main APIs are `mwifiex_process_sta_rx_packet` and `mwifiex_process_rx_packet`. Internal helper `mwifiex_discard_gratuitous_arp` drops gratuitous ARP or IPv6 neighbor advertisement frames while hotspot 2.0 handling is enabled. Important data structures are `struct rxpd`, `struct rx_packet_hdr`, `struct mwifiex_private`, `struct mwifiex_adapter`, `struct mwifiex_sta_node`, `struct sk_buff`, Ethernet headers, IPv6/ICMPv6 headers, and the firmware SNAP header layouts.

## Control Flow
`mwifiex_process_sta_rx_packet` reads `rxpd`, verifies that offset and length fit inside the skb, and routes management frames to `mwifiex_process_mgmt_packet`. Non-unicast or non-11n traffic goes directly to `mwifiex_process_rx_packet`. For reorderable unicast traffic, it chooses the transmitter address from the peer or AP, updates sequence tracking, updates TDLS peer signal if applicable, and calls `mwifiex_11n_rx_reorder_pkt`. `mwifiex_process_rx_packet` converts SNAP frames to Ethernet II where possible, strips the RX descriptor/header bytes, optionally discards gratuitous ARP/NA, notifies TDLS action handling, records histogram data, and calls `mwifiex_recv_packet`.

## Dependencies
The file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `11n_aggr.h`, `11n_rxreorder.h`, IPv6, and neighbor discovery headers. It relies on shared utility receive delivery, management-frame processing, TDLS action parsing, histogram helpers, 11n reorder code, and firmware capability macros.

## Integration Points
Generic RX dispatch in `txrx.c` calls this file for non-uAP interfaces. It feeds the common network-stack ingress path in `util.c`, the TDLS state machine in `tdls.c`, and the 11n reorder subsystem. Per-peer station entries are updated for TDLS receive sequence and signal.

## Risks
RX offset/length validation is central; missed validation would lead to malformed skb access. TDLS detection uses fields from the pre-stripped header, so ordering of header conversion and action-frame parsing matters. The source snapshot has a duplicated `if (ret)` line in the management packet branch, which may indicate a merge or generation artifact and should be build-checked.

## Test/Build Signals
Validation should include station RX for unicast, multicast, management frames, 11n reordered traffic, BAR packets, TDLS action frames, and hotspot gratuitous ARP/IPv6 NA filtering. Build output should confirm the duplicated line does not break compilation in this repository snapshot.
