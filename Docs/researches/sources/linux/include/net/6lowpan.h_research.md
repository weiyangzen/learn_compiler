# Research: sources/linux/include/net/6lowpan.h

## Purpose
This header defines core 6LoWPAN networking helpers for IPv6 header compression/decompression over low-power links, especially IEEE 802.15.4 and BTLE. It provides device private layout, IPHC context tables, link-layer address helpers, skb parsing helpers, and netdevice registration APIs.

## Important APIs and Data Structures
Constants define EUI-64 length, LOWPAN dispatch values, IPHC maximum header sizes, and the 16-entry context table size. `struct lowpan_iphc_ctx` and `lowpan_iphc_ctx_table` hold compression contexts. `struct lowpan_dev` is the lowpan netdev private prefix with link-layer type, debugfs entry, context table, and aligned private tail. IEEE 802.15.4-specific helpers include `lowpan_802154_dev`, `lowpan_802154_neigh`, and `lowpan_802154_cb`. Public functions include netdevice register/unregister variants plus `lowpan_header_decompress()` and `lowpan_header_compress()`.

## Control Flow
Receive paths inspect the dispatch byte with `lowpan_is_ipv6()` or `lowpan_is_iphc()`, fetch inline compressed fields from the skb with `lowpan_fetch_skb()`, reconstruct IPv6/link-local addresses, and call `lowpan_header_decompress()`. Transmit paths ensure adequate headroom, push compressed fields with `lowpan_push_hc_data()`, and call `lowpan_header_compress()`. Device setup allocates enough private space with `LOWPAN_PRIV_SIZE()` and registers the netdevice with a link-layer type.

## Dependencies
The header depends on debugfs, IPv6 networking, net namespaces, skb helpers, and IEEE 802.15.4/mac802154 support. It uses kernel bit operations, spinlocks, `struct net_device`, `struct sk_buff`, and IPv6 address structures.

## Integration Points
It integrates lowpan virtual netdevices with IPv6, neighbor private data, IEEE 802.15.4 devices, debug dumping, and compression context operations supplied by lower layers.

## Risks
Compressed header parsing is length-sensitive; callers must respect the boolean error convention of `lowpan_fetch_skb()`. The skb control block overlay must fit and not conflict with other users. Context table flags require synchronization. Incorrect link-layer address reconstruction can produce invalid IPv6 link-local addresses.

## Test and Build Signals
Build coverage requires 6LoWPAN, IPv6, and link-layer options such as IEEE 802.15.4. Runtime signals include successful lowpan netdevice registration, correct IPv6 and IPHC dispatch handling, compression/decompression round trips, short-address validation, context-table use, and no skb under-read under malformed frames.
