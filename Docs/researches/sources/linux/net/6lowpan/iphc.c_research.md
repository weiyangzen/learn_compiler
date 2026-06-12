# Research: sources/linux/net/6lowpan/iphc.c

## Purpose

`iphc.c` implements RFC6282-style 6LoWPAN IPv6 header compression and decompression. It transforms full IPv6 headers into compact IPHC headers for low-power links and reconstructs IPv6 headers on receive, using link-layer addresses, IPHC contexts, multicast compression rules, and optional next-header compression handlers.

## Important APIs/Data Structures

- Public API: `lowpan_header_compress()` and `lowpan_header_decompress()`.
- IPHC field masks: `LOWPAN_IPHC_TF_*`, `LOWPAN_IPHC_NH`, `LOWPAN_IPHC_HLIM_*`, `LOWPAN_IPHC_CID`, `LOWPAN_IPHC_SAC`, `LOWPAN_IPHC_SAM_*`, `LOWPAN_IPHC_M`, `LOWPAN_IPHC_DAC`, and `LOWPAN_IPHC_DAM_*`.
- Context lookup: `lowpan_iphc_ctx_get_by_id()`, `lowpan_iphc_ctx_get_by_addr()`, and `lowpan_iphc_ctx_get_by_mcast_addr()`.
- Address codecs: `lowpan_iphc_uncompress_addr()`, `lowpan_iphc_uncompress_ctx_addr()`, `lowpan_uncompress_multicast_daddr()`, `lowpan_uncompress_multicast_ctx_daddr()`, `lowpan_compress_ctx_addr()`, and `lowpan_compress_addr_64()`.
- Traffic class/flow label codecs: `lowpan_iphc_tf_decompress()` and `lowpan_iphc_tf_compress()`.
- Link-layer helpers: 802.15.4-specific and generic EUI-48/EUI-64 address compression/uncompression helpers.

## Control Flow

Decompression consumes IPHC bytes from the skb, optionally reads a context id byte, reconstructs IPv6 traffic class and flow label, reads or elides next-header and hop-limit fields, then reconstructs source and destination addresses. Source and destination address paths branch by SAC/DAC context bits, multicast bit, SAM/DAM modes, and lowpan link-layer type. If next-header compression is set, it delegates to `lowpan_nhc_do_uncompression()`; otherwise it reserves space for a full IPv6 header. Finally it computes payload length, pushes a full `struct ipv6hdr`, resets skb headers, and copies the reconstructed header.

Compression verifies the skb protocol is IPv6, starts an IPHC header buffer, finds destination and source contexts under the per-device context lock, emits a CID byte if needed, compresses traffic class/flow label and hop limit, decides whether next-header compression is available through `lowpan_nhc_check_compression()`, and compresses source and destination addresses. It handles unspecified, link-local, context-based, and multicast addresses separately. If NHC is selected, it calls `lowpan_nhc_do_compression()`. The full IPv6 header is then pulled and replaced with the compact IPHC bytes.

## Dependencies

The file depends on lowpan skb helpers from `net/6lowpan.h`, IPv6 address helpers, netdevice state, IEEE 802.15.4 address formats, the internal lowpan header, and NHC registration/check/compress/decompress APIs from `nhc.h`.

## Integration Points

Lower-layer 6LoWPAN drivers call the exported compression/decompression functions. `core.c` initializes the context table used here, and `debugfs.c` can update that table at runtime. `Makefile` and `Kconfig` determine which NHC modules are available for `lowpan_nhc_*` delegation.

## Risks

Packet parsing must reject short skbs consistently; most field reads use `lowpan_fetch_skb()` and return `-EINVAL` or `-EIO` on failure. Context lookup is protected while copying context entries for compression, but debugfs can change contexts between packets. Address compression decisions depend on exact byte patterns, link-layer address mode, and IPv6 prefix assumptions. The `lowpan_is_linklocal_zero_padded` macro references `hdr`, so it is safe only in scopes where that identifier is the intended IPv6 header pointer. NHC delegation can fail after some header bytes have been prepared.

## Test/Build Signals

Build coverage depends on `CONFIG_6LOWPAN` and NHC module availability. Runtime tests should round-trip IPv6 packets through `lowpan_header_compress()` and `lowpan_header_decompress()` for inline addresses, link-local EUI-derived addresses, context-based addresses, multicast compression sizes, hop limits 1/64/255/other, traffic class/flow label combinations, and next-header compression enabled and absent.
