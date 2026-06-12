# Research: sources/linux/include/trace/events/net.h

## Purpose
Defines core `net` tracepoints for transmit start/completion/timeout and receive ingress/exit paths, including verbose socket-buffer metadata.

## Important APIs/Data Structures
`net_dev_start_xmit`, `net_dev_xmit`, `net_dev_xmit_timeout`, `net_dev_queue`, `netif_receive_skb`, `netif_rx`, verbose RX entry events (`napi_gro_frags_entry`, `napi_gro_receive_entry`, `netif_receive_skb_entry`, `netif_receive_skb_list_entry`, `netif_rx_entry`), and RX exit events. Structures include `struct sk_buff`, `struct net_device`, VLAN/IP header fields, and optional busy-poll state.

## Control Flow
TX call sites snapshot skb length, queue mapping, protocol, device name, and return codes. RX entry traces capture skb metadata before delivery; exit traces capture return values. Conditional busy-poll fields are present under `CONFIG_NET_RX_BUSY_POLL`.

## Dependencies
Includes `linux/skbuff.h`, `linux/netdevice.h`, `linux/if_vlan.h`, `linux/ip.h`, `linux/tracepoint.h`, and `net/busy_poll.h`.

## Integration Points
The header supplies core networking tracepoints used by drivers, qdisc, GRO, and receive-delivery functions. Generated events appear in the `net` namespace and are common inputs for perf, ftrace, and BPF network latency analysis.

## Risks
Verbose skb traces may expose interface names, protocol values, packet lengths, queue mappings, and partial header information. Callers must trace while skb contents are still valid and linear data assumptions hold for accessed headers.

## Test/Build Signals
A successful kernel build confirms tracepoint layout and conditional fields. Runtime checks include enabling `net:net_dev_start_xmit` and RX entry/exit probes while generating network traffic.
