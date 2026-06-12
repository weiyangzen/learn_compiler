# Research: sources/linux/net/ieee802154/6lowpan/tx.c

## Purpose

`tx.c` implements transmit-side 6LoWPAN over IEEE 802.15.4. It builds IEEE 802.15.4 addressing information from IPv6/neighbor data, compresses IPv6 headers into 6LoWPAN form, emits IEEE 802.15.4 MAC headers, and fragments oversized lowpan datagrams into FRAG1/FRAGN frames.

## Important APIs and Data Structures

- Public entry points are `lowpan_header_create()` and `lowpan_xmit()`.
- Address staging uses `struct lowpan_addr_info` stored in skb headroom and accessed through `lowpan_skb_priv()`.
- Header/compression helper is `lowpan_header()`.
- Fragment helpers are `lowpan_alloc_frag()`, `lowpan_xmit_fragment()`, and `lowpan_xmit_fragmented()`.
- Fragment constants are `LOWPAN_FRAG1_HEAD_SIZE` and `LOWPAN_FRAGN_HEAD_SIZE`.

## Control Flow

`lowpan_header_create()` is called by networking header creation. For IPv6 packets it records source and destination IEEE 802.15.4 addressing in reserved skb headroom: broadcast maps to short broadcast, known neighbor short addresses are preferred, otherwise long EUI-64 addresses are used. Source address selection prefers the WPAN short address when valid, otherwise the extended address.

`lowpan_xmit()` ensures sufficient headroom/tailroom and unshared skb data, compresses the IPv6 header with `lowpan_header()`, builds the WPAN MAC header, then compares payload length with `ieee802154_max_payload()`. Frames that fit are queued directly to the backing WPAN device. Oversized frames call `lowpan_xmit_fragmented()`, which allocates FRAG1 and FRAGN skbs, writes datagram size/tag/offset fields, sends each fragment, updates lowpan TX stats, and consumes or frees the original skb.

## Dependencies

The file depends on generic 6LoWPAN compression helpers, IPv6 neighbor discovery, IEEE 802.15.4 netdevice/mac802154 header helpers, skb allocation and queueing, lowpan private device data, and `6lowpan_i.h`.

## Integration Points

`core.c` installs `lowpan_header_create()` in `header_ops` and `lowpan_xmit()` in `net_device_ops`. `rx.c` and `reassembly.c` implement the peer receive-side handling for IPHC, IPv6 dispatch, and fragment dispatches emitted here. `header_ops.c` from the IEEE 802.15.4 core provides `wpan_dev_hard_header()` and header parsing used for payload-budget calculations.

## Risks

The transmit path relies on skb headroom containing `lowpan_addr_info`; insufficient headroom triggers a warning in `lowpan_skb_priv()`. Fragment sizes must be rounded to 8-byte units except for the final fragment, and datagram offsets must account for bytes saved by header compression. Fragment tag increments are per lowpan device and can wrap. Error handling must avoid leaking generated fragments or double-freeing the original skb.

## Test and Build Signals

Build signals include successful linkage with generic lowpan compression and IEEE 802.15.4 header helpers. Runtime signals include correct short/long address selection, direct transmission for packets within `ieee802154_max_payload()`, FRAG1/FRAGN generation for larger IPv6 packets, TX stats reflecting original datagram size, and successful reassembly/decompression by a receiving lowpan peer.
