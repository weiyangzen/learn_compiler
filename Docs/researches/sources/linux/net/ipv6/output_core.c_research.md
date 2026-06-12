# Research: sources/linux/net/ipv6/output_core.c

## Purpose
This file provides small IPv6 output helpers needed by core networking components, including fragment ID selection, first-fragment-option location, and local output handoff through netfilter and dst output.

## Important APIs/Data Structures
Exported functions include `ipv6_proxy_select_ident()`, `ipv6_select_ident()`, `ip6_find_1stfragopt()`, `__ip6_local_out()`, and `ip6_local_out()`. It operates on `struct sk_buff`, `struct flowi6`-relevant IPv6 header fields, and the IPv6 control block `IP6CB`.

## Control Flow
Fragment ID helpers call `__ipv6_select_ident()`, currently backed by random 32-bit selection, and return network-byte-order IDs. `ipv6_proxy_select_ident()` reads source/destination addresses from the skb header for tap/UFO compatibility. `ip6_find_1stfragopt()` walks IPv6 extension headers until it finds the position where a Fragment header should be inserted, respecting hop-by-hop, routing, and selected destination-options ordering. `__ip6_local_out()` sets payload length and control-block next-header offset, runs l3mdev output handling, sets protocol, and invokes the LOCAL_OUT netfilter hook. `ip6_local_out()` calls `dst_output()` directly when the hook returns accept-as-1.

## Dependencies
It depends on IPv6 header helpers, skb header access, l3mdev output handling, netfilter LOCAL_OUT hooks, and destination output.

## Integration Points
Many IPv6 send paths use `ip6_local_out()` to enter netfilter and transmit. Fragmentation paths use `ip6_find_1stfragopt()`. Virtual/tap drivers can use `ipv6_proxy_select_ident()` when userspace requested offload without an ID.

## Risks
Extension-header ordering in `ip6_find_1stfragopt()` is subtle, especially destination options before and after routing headers. `__ip6_local_out()` returns netfilter hook status, so callers must interpret return value correctly. The random fragment ID policy avoids predictable IDs but any change affects fragmentation behavior.

## Test/Build Signals
Signals include IPv6 output packets traversing LOCAL_OUT hooks, correct payload length updates, successful l3mdev handling, valid fragment header insertion offsets for extension-header combinations, and exported symbol availability for dependent modules.
