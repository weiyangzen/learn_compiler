# Research: sources/linux/net/ieee802154/6lowpan/rx.c

## Purpose

`rx.c` implements receive dispatch for IEEE 802.15.4 6LoWPAN packets. It registers an `ETH_P_IEEE802154` packet handler, validates candidate frames, maps them to the associated lowpan netdevice, handles IPHC, fragmentation, and plain IPv6 dispatches, and drops unsupported or reserved 6LoWPAN dispatch types.

## Important APIs and Data Structures

- Packet handler lifecycle is `lowpan_rx_init()` and `lowpan_rx_exit()`.
- Main receive entry is `lowpan_rcv()`.
- Dispatch helpers include `lowpan_rx_h_iphc()`, `lowpan_rx_h_frag()`, `lowpan_rx_h_ipv6()`, `lowpan_rx_h_esc()`, `lowpan_rx_h_hc1()`, `lowpan_rx_h_dff()`, `lowpan_rx_h_bc0()`, and `lowpan_rx_h_mesh()`.
- Delivery helpers are `lowpan_give_skb_to_device()`, `lowpan_rx_handlers_result()`, and `lowpan_invoke_rx_handlers()`.
- `lowpan_iphc_decompress()` parses IEEE 802.15.4 addresses and calls generic lowpan decompression.

## Control Flow

`lowpan_rcv()` rejects non-IEEE 802.15.4 devices, `PACKET_OTHERHOST`, invalid MAC addressing, empty payloads, NALP, and reserved dispatch values. It looks up the lowpan virtual device through `wdev->ieee802154_ptr->lowpan_dev`, clones/unshares the skb when handlers may mutate it, switches `skb->dev` to the lowpan device, and invokes dispatch handlers in priority order: IPHC, fragmentation, plain IPv6, then unsupported legacy/extension dispatches.

IPHC packets set non-fragment metadata, decompress to IPv6, and are queued to the lowpan device. Fragment dispatches call `lowpan_frag_rcv()` and treat a completed reassembly as queued. Plain IPv6 dispatch strips the one-byte dispatch and queues the packet. Unsupported dispatches emit rate-limited warnings and drop.

## Dependencies

The file depends on ARP hardware types, generic 6LoWPAN dispatch/decompression helpers, mac802154 helpers, IEEE 802.15.4 netdevice/header parsing, skb sharing APIs, packet handler registration, and private 6LoWPAN declarations.

## Integration Points

`core.c` registers and unregisters this packet handler based on lowpan device open count. `reassembly.c` supplies `lowpan_frag_rcv()` and calls back into `lowpan_rx_h_ipv6()` for completed fragments. `tx.c` creates frames that this RX path expects to decompress or reassemble on peer devices.

## Risks

Receive handlers mutate skb data and device assignment, so shared skbs must be copied or unshared before IPHC/FRAG1 handling. Dispatch ordering matters because fragments and IPHC are common and some dispatch patterns overlap by bit masks. `lowpan_rx_handlers_result()` intentionally falls through after freeing unusable packets; future edits must preserve skb ownership semantics. Reserved dispatch ranges are based on a fixed IANA snapshot documented in the source.

## Test and Build Signals

Build signals include successful packet handler linkage and generic lowpan helper availability. Runtime signals include IPv6 packets delivered with `ETH_P_IPV6`, RX packet/byte stats increasing on the lowpan device, malformed dispatches dropped with rate-limited warnings, correct fragment completion behavior, and no skb double-free or use-after-free under shared skb input.
