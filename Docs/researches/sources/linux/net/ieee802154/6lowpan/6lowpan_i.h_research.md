# Research: sources/linux/net/ieee802154/6lowpan/6lowpan_i.h

## Purpose

`6lowpan_i.h` is the private header for the IEEE 802.15.4 6LoWPAN module. It defines receive-handler result values, fragmentation dispatch constants, the fragment reassembly key/queue types, and cross-file function prototypes for core, RX, TX, and reassembly code.

## Important APIs and Data Structures

- `lowpan_rx_result` and values `RX_CONTINUE`, `RX_DROP_UNUSABLE`, `RX_DROP`, and `RX_QUEUED` define private RX-handler outcomes.
- Fragment dispatch constants are `LOWPAN_DISPATCH_FRAG1` and `LOWPAN_DISPATCH_FRAGN`.
- `struct frag_lowpan_compare_key` keys reassembly by datagram tag, datagram size, source address, and destination address.
- `struct lowpan_frag_queue` wraps `struct inet_frag_queue`.
- Prototypes include `lowpan_frag_rcv()`, `lowpan_net_frag_init()`, `lowpan_net_frag_exit()`, `lowpan_rx_init()`, `lowpan_rx_exit()`, `lowpan_header_create()`, `lowpan_xmit()`, `lowpan_iphc_decompress()`, and `lowpan_rx_h_ipv6()`.

## Control Flow

The header itself does not run code; it defines the internal contracts used by the module. `core.c` registers link and module lifecycle hooks, `rx.c` dispatches incoming frames and calls `lowpan_frag_rcv()` or decompression helpers, `reassembly.c` queues fragments and reinvokes RX handlers after reassembly, and `tx.c` uses the header creation and transmit prototypes exposed here.

## Dependencies

It depends on list handling, IEEE 802.15.4 netdevice types, inet fragment infrastructure, and generic 6LoWPAN helpers from `<net/6lowpan.h>`.

## Integration Points

All files in `net/ieee802154/6lowpan` include this header to share dispatch values, receive return semantics, and lifecycle function declarations. The fragment key mirrors address data parsed from IEEE 802.15.4 headers by RX/reassembly code.

## Risks

The `lowpan_rx_result` enum is `__bitwise`, so callers should not mix arbitrary integers with RX states. Fragment keys include full source/destination address structures; any parsing mismatch can separate fragments into different queues. The header exposes only private APIs, so changing prototypes requires coordinated edits across all 6LoWPAN implementation files.

## Test and Build Signals

Build signals include consistent compilation of `core.o`, `rx.o`, `reassembly.o`, and `tx.o` into `ieee802154_6lowpan.o`. Runtime signals include correct dispatch from RX to reassembly, successful reassembled IPv6 delivery, and clean module initialization/exit through the declared lifecycle hooks.
