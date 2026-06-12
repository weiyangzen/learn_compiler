# Research: sources/linux/net/ife/ife.c

## Purpose
This file implements helper routines for Inter-FE encapsulation. It can prepend an IFE metadata header to an skb, remove that header on decode, and encode/decode aligned TLV metadata entries inside the IFE metadata block.

## Important APIs and Data Structures
- `struct ifeheadr` stores the total metadata length (`metalen`) followed by variable TLV bytes.
- `ife_encode()` expands skb headroom, preserves the original outer hardware header, inserts an IFE metadata length field, and returns a pointer to TLV storage.
- `ife_decode()` validates/pulls the IFE header and returns TLV storage plus decoded metadata length.
- `struct meta_tlvhdr` defines TLV `type` and `len` fields.
- `ife_tlv_meta_decode()`, `ife_tlv_meta_next()`, and `ife_tlv_meta_encode()` parse, advance, and write metadata TLVs.
- All helper routines are exported with `EXPORT_SYMBOL_GPL()`.

## Control Flow
Encoding computes `metalen + IFE_METAHDRLEN`, ensures skb headroom with `skb_cow_head()`, pushes room for the metadata header plus device hard header, copies the existing Ethernet/device header to the new front, resets the MAC header, writes network-order total metadata length, and returns the first TLV byte. Decoding first ensures the fixed header is pullable, reads the network-order metadata length, rejects too-small values, ensures the full encoded area is pullable, advances the MAC header and skb data past the IFE encapsulation, and reports metadata payload length.

TLV decode validates that the header and aligned payload fit before the IFE metadata end pointer, returns host-order type and data length, and optionally returns aligned total length. TLV encode writes a packed network-order type/length word, zeroes padded payload space, copies the caller data, and returns the aligned total size.

## Dependencies
The file depends on skb headroom/pull helpers, device hard-header length, netlink attribute alignment macros such as `NLA_HDRLEN`, `NLA_ALIGN()`, and `nla_total_size()`, and IFE constants from `<net/ife.h>`.

## Integration Points
Traffic-control IFE actions and other IFE users call these exported helpers to manipulate skb-embedded metadata. The module metadata identifies this as the "Inter-FE LFB action" implementation.

## Risks
Correctness depends on skb device metadata being set, especially `skb->dev->hard_header_len`. TLV validation must prevent overrun and alignment overflow; `__ife_tlv_meta_valid()` handles minimum length, alignment overflow, and end-bound checks. Encoders assume the caller provides metadata in network-order-compatible form and sufficient metadata length planning. Decode changes skb data and MAC header positions, so callers must not reuse stale header pointers.

## Test and Build Signals
Build signals include `CONFIG_NET_IFE` enabling `ife.o` and successful GPL symbol exports. Runtime tests should cover encode/decode round trips with multiple TLVs, malformed TLV lengths, too-short IFE headers, insufficient pullable data, and alignment padding behavior.
