# Research: sources/linux/drivers/net/ethernet/sun/sunvnet_common.c

## Purpose
This file implements the shared Sun LDOM virtual-network support library used by vnet/vsw-style drivers. It handles VIO attribute negotiation, TX dring allocation and triggers, RX dring walking, LDC event processing, NAPI polling, checksum/offload shaping, multicast control messages, TX cleanup timers, queue accounting, and port reset.

## Important APIs/Data Structures
Exported APIs include `sunvnet_send_attr_common`, `sunvnet_handle_attr_common`, `sunvnet_handshake_complete_common`, `sunvnet_poll_common`, `sunvnet_event_common`, `sunvnet_start_xmit_common`, `sunvnet_clean_timer_expire_common`, `sunvnet_tx_timeout_common`, `sunvnet_open_common`, `sunvnet_close_common`, `sunvnet_set_rx_mode_common`, `sunvnet_set_mac_addr_common`, `sunvnet_port_free_tx_bufs_common`, `vnet_port_reset`, `sunvnet_port_is_up_common`, `sunvnet_poll_controller_common`, `sunvnet_port_add_txq_common`, and `sunvnet_port_rm_txq_common`.

The main structures are `struct vnet_port`, `struct vnet`, `struct vnet_tx_entry`, and `struct vnet_mcast_entry` from `sunvnet_common.h`, plus VIO types such as `struct vio_dring_state`, `struct vio_net_desc`, `struct vio_net_attr_info`, and `struct vio_dring_data`.

## Control Flow
Attribute negotiation allocates the TX ring, sends local MAC/MTU/xfer-mode/options/LSO capability, handles peer attributes, negotiates MTU by protocol version, enables VIO TX dring mode for newer versions, and disables TSO when peer limits are unsupported. Handshake completion initializes send/receive sequence counters for both RX and TX drings.

LDC events are converted into NAPI work by disabling the interrupt and scheduling the port NAPI. NAPI first handles RESET and UP events, then reads LDC messages until the budget is reached or no data remains. DATA/INFO messages drive RX dring walking, DATA/ACK messages advance TX completion, CTRL multicast messages are acknowledged/handled, and other control messages are delegated to the VIO control engine.

RX processing fetches peer descriptors through `ldc_get_dring_entry`, validates length against negotiated MTU/TSO limits, copies 8-byte-aligned packet data with the six-byte protocol skip, reconstructs checksums for newer protocol descriptors, updates stats, returns descriptors as DONE, and sends ACTIVE or STOPPED ACKs. TX processing chooses a port through a caller-provided callback, handles MTU errors with ICMP/ICMPv6 packet-too-big responses, reshapes SKBs for alignment/cookie limits, computes full checksums when needed, maps the SKB into LDC cookies, publishes the descriptor with a DMA write barrier, sends a start trigger when required, updates stats, and arms the cleanup timer.

## Dependencies
The file depends on Linux module, netdevice, SKB/GSO, checksum, IPv4/IPv6 ICMP, highmem page mapping, timers, NAPI, tracepoints, SPARC VIO and LDC APIs, and constants/types from `sunvnet_common.h`. Optional IPv6 logic is guarded with `CONFIG_IPV6`, and poll-controller support is guarded with `CONFIG_NET_POLL_CONTROLLER`.

## Integration Points
`sunvnet.c` calls these functions through netdev operations and VIO callbacks. Peer logical-domain networking endpoints interact through VIO control/data messages, exported descriptor rings, and LDC memory-copy/map operations. The multicast helpers translate Linux multicast list changes into `VNET_MCAST_INFO` control messages for switch ports.

## Risks
The VIO protocol is sequence-sensitive; stale `rcv_nxt`/`snd_nxt` or missed STOPPED ACKs can stall traffic. TX descriptor publishing relies on `dma_wmb` before setting `VIO_DESC_READY`. The `start_cons` state mediates a race between ACK handling and transmit triggers. SKB shaping must preserve checksum metadata while satisfying 8-byte alignment and cookie-count limits. Offload segmentation rewrites GSO metadata and recursively transmits segments, which makes queue-space accounting important. `sunvnet_tx_timeout_common` is currently a stub, so recovery relies mostly on reset events and cleanup.

## Test/Build Signals
Build requires VIO/LDC headers and should cover IPv6-enabled and IPv6-disabled configurations. Runtime coverage should include VIO version negotiation from 1.0 through 1.8, MTU and LSO negotiation, RX ACK batching and NAPI budget resume, TX ring full/queue wake behavior, LDC trigger `-EAGAIN` retries, checksum flags for protocol 1.8, GSO segmentation, multicast add/delete messages, reset/up event handling, and cleanup timer freeing TX SKBs.
