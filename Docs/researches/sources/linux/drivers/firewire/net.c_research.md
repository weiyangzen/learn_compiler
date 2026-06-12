# Research: sources/linux/drivers/firewire/net.c

## Purpose
This file implements IP networking over IEEE 1394 for IPv4 RFC 2734 and, when IPv6 is enabled, RFC 3146. It presents each FireWire card as an `ARPHRD_IEEE1394` Linux network device, advertises the corresponding unit directories in the local config ROM, receives unicast write-block packets and broadcast GASP stream packets, reassembles RFC 2374 fragments, and transmits packets through FireWire asynchronous transactions or broadcast stream data.

## Important APIs/Data Structures
The main device state is `struct fwnet_device`, which owns the `net_device`, FireWire address handler, broadcast ISO receive context and buffer, peer list, queue accounting, local FIFO address, and card pointer. `struct fwnet_peer` tracks one remote FireWire IP unit by GUID, current node/generation, speed, max payload, outgoing datagram label, and partial receive datagrams. `struct fwnet_partial_datagram` and `struct fwnet_fragment_info` model RFC 2374 reassembly state. `struct fwnet_packet_task` tracks a network skb as it is fragmented and sent through one or more FireWire transactions.

## Control Flow
Module initialization registers RFC 2734 and optional RFC 3146 config ROM descriptors, creates a packet-task slab cache, and registers a FireWire unit driver. `fwnet_probe()` either finds an existing per-card `fwnet_device` or allocates and registers a new `firewire%d` netdev, starts a local high-memory FIFO address handler, constructs the IEEE 1394 hardware address from the card GUID/max receive/link speed/FIFO, then adds a peer for the discovered unit. `fwnet_open()` starts the broadcast ISO receive context and carrier state; `fwnet_stop()` stops the net queue and broadcast receive context.

Receive flow enters either `fwnet_receive_packet()` for unicast write-block requests to the local FIFO or `fwnet_receive_broadcast()` for GASP packets on channel 31. Both validate the envelope, then call `fwnet_incoming_packet()`. Unfragmented datagrams are copied directly into an skb and passed to `fwnet_finish_incoming_packet()`. Fragmented datagrams are keyed by peer and datagram label, checked for overlap and size mismatches, reassembled into a reserved skb buffer, and delivered when the fragment coverage reaches the datagram size. Delivery builds the pseudo link-layer header, sets packet type/protocol, and submits with `netif_rx()`.

Transmit flow enters `fwnet_tx()`, validates the pseudo header protocol, chooses broadcast stream mode for multicast destinations or peer FIFO write-block mode for unicast GUID destinations, computes whether the datagram fits unfragmented, and initializes an `fwnet_packet_task`. `fwnet_send_packet()` prepends RFC 2734/2374 and optional GASP headers, then calls `fw_send_request()`. Completion callbacks either advance to the next fragment with adjusted offsets and labels or finish/drop the datagram and update queue statistics.

## Dependencies
The file depends on Linux networking headers, neighbour header caching, skb allocation/manipulation, ethtool link reporting, slab caches, spinlocks/mutexes, FireWire core unit driver registration, address handlers, ISO contexts, descriptors, asynchronous transaction APIs, and FireWire constants. It also uses `net/firewire.h` for the hardware address layout and header length definitions.

## Integration Points
The `fw_driver` named by `KBUILD_MODNAME` binds to units whose config ROM specifier/version match the IANA RFC 2734 or RFC 3146 entries. The local `fw_descriptor` objects make this host advertise IP-over-1394 capability. The netdev hooks are `ndo_open`, `ndo_stop`, and `ndo_start_xmit`, with custom `header_ops` for FireWire ARP-style addresses. FireWire core calls the address handler for remote write requests and the ISO receive callback for broadcast packets.

## Risks
Fragment reassembly is bounded by `FWNET_MAX_FRAGMENTS`, but it still carries overlap, stale-generation, and partial-datagram cleanup risks; the source explicitly notes that bus updates should abort partially sent or received fragments. Queue accounting spans network softirq and FireWire completion callbacks and relies on `dev->lock` plus `enqueued`/`outstanding_pkts` state. Broadcast receive uses mapped ISO pages and must requeue buffers reliably after every callback. `fwnet_tx()` returns `NETDEV_TX_OK` even on drop paths by design, so failures are visible mainly through statistics. Remote peer addressing is generation-sensitive and can go stale across bus resets.

## Test/Build Signals
Build signals include successful compilation of the FireWire net module with optional IPv6 branches and linkage to `fw_core_add_descriptor()`, `driver_register()`, and netdev APIs. Runtime signals include creation of `firewire%d`, descriptor advertisement for RFC 2734/3146, carrier changes when peers appear/disappear, successful ARP/IP/IPv6 traffic over both unicast FIFO and broadcast GASP paths, bounded `tx_dropped`/`rx_dropped`, and no warnings when removing the last peer with queued datagrams.
