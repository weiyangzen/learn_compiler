# Research: sources/linux/net/ipv6/rpl_iptunnel.c

## Purpose

`rpl_iptunnel.c` implements the lightweight tunnel (`lwtunnel`) encapsulation type for IPv6 RPL Segment Routing. It accepts a route-attached RPL source routing header from netlink, validates it, stores it in lwtunnel state, and applies it to packets on input or output by inserting an inline compressed RPL SRH and redirecting the packet through a cached or newly resolved IPv6 route.

Unlike generic SRv6 tunnel support, this file is specific to RPL. It only supports IPv6 packets and an inline SRH transformation.

## Important APIs and Data Structures

- `struct rpl_iptunnel_encap` stores the flexible RPL SRH payload configured on the route.
- `struct rpl_lwt` wraps a `struct dst_cache` plus `rpl_iptunnel_encap`; it is stored in `lwtunnel_state->data`.
- `rpl_iptunnel_policy` accepts `RPL_IPTUNNEL_SRH` as a binary netlink attribute.
- `rpl_validate_srh()` verifies the configured RPL SRH length, segment count, lack of compression, loop safety via `ipv6_chk_rpl_srh_loop()`, and multicast restrictions.
- `rpl_build_state()` parses route encap attributes and allocates the `LWTUNNEL_ENCAP_RPL` state.
- `rpl_do_srh_inline()` rewrites an skb by inserting a compressed RPL SRH after the IPv6 header.
- `rpl_output()` and `rpl_input()` are the lwtunnel packet callbacks.
- `rpl_fill_encap_info()`, `rpl_encap_nlsize()`, and `rpl_encap_cmp()` support route dump and route comparison.
- `rpl_init()` and `rpl_exit()` register and unregister the lwtunnel ops.

## Control Flow

Route setup begins in `rpl_build_state()`. It rejects non-IPv6 route families, parses nested attributes with `rpl_iptunnel_policy`, requires `RPL_IPTUNNEL_SRH`, checks the raw header length, and calls `rpl_validate_srh()`. The validator requires an uncompressed configured SRH (`cmpri == 0`, `cmpre == 0`), at least one segment, a segment byte length consistent with `segments_left`, no loops according to the IPv6 RPL helper, and a non-multicast last segment. On success, the function allocates enough lwtunnel state for `struct rpl_lwt` plus the SRH, initializes its dst cache, copies the SRH, sets input and output redirect flags, and returns it.

Packet transformation starts from `rpl_output()` or `rpl_input()`, both of which retrieve the route's `rpl_lwt` and try `dst_cache_get()` under bottom-half protection. They call `rpl_do_srh()`, which requires `ETH_P_IPV6`, extracts the configured SRH from the skb dst lwtstate, and calls `rpl_do_srh_inline()`.

`rpl_do_srh_inline()` copies the old IPv6 header, builds a temporary expanded SRH where configured segments are shifted left and the original destination becomes the final segment, compresses that expanded SRH relative to the first configured segment with `ipv6_rpl_srh_compress()`, grows skb headroom, pulls and pushes headers, restores the IPv6 header, writes the compressed RPL SRH, sets SRH `nexthdr`, changes the IPv6 `nexthdr` to routing, and sets the packet destination to the first configured segment.

After transformation, `rpl_output()` resolves a new route with `ip6_route_output()` when the cache misses, avoids caching loops by comparing lwtstate pointers, grows link-layer headroom if needed, swaps the skb dst, and calls `dst_output()`. `rpl_input()` performs the analogous receive-side flow by calling `ip6_route_input()` on cache miss, forcing a dst reference, caching when safe, then calling `dst_input()`.

Route dumping uses `nla_put_rpl_srh()` to copy the stored SRH back into `RPL_IPTUNNEL_SRH`. Route comparison checks total SRH size and then byte-compares the stored encap data.

## Dependencies

The file depends on `linux/rpl_iptunnel.h` for user-visible RPL tunnel attributes, `net/rpl.h` for RPL SRH helpers, `net/lwtunnel.h` for lwtunnel registration, `net/dst_cache.h` for route caching, `net/ip6_route.h` for route resolution, and `net/ipv6.h` for IPv6 skb/header helpers.

It calls into the RPL helper file for `ipv6_rpl_srh_compress()`, into IPv6 route code for `ip6_route_output()` and `ip6_route_input()`, and into lwtunnel core with `lwtunnel_encap_add_ops()` / `lwtunnel_encap_del_ops()`.

## Integration Points

- Route configuration: userspace supplies `LWTUNNEL_ENCAP_RPL` with `RPL_IPTUNNEL_SRH`; the file validates and stores it.
- Packet forwarding/output: lwtunnel core invokes `.input` and `.output`, which modify the packet and re-route it.
- Destination cache: each RPL lwt state keeps a single `dst_cache`, used by both input and output paths.
- RPL compression: `ipv6_rpl_srh_compress()` produces the compact on-wire header from the expanded temporary list.
- IPv6 route recursion protection: both input and output cache paths avoid caching a dst whose lwtstate is the same as the original route's lwtstate.

## Risks

- `rpl_do_srh_inline()` allocates a temporary buffer sized from `segments_left`; malformed or future header layouts could make the `struct_size()` assumption important.
- Configured SRHs must be uncompressed. If userspace supplies already-compressed headers, validation rejects them; changing that contract requires careful updates to insertion logic.
- Both input and output paths mutate the skb before route lookup cache miss handling is complete. Error paths must drop the skb exactly once and release any dst reference.
- Cache-loop avoidance compares lwtstate pointers. If route state sharing semantics change, this protection may need reassessment.
- Header length math mixes `hdrlen` units, byte counts, and `sizeof(struct ipv6hdr)`. Incorrect changes can produce payload length, checksum, or transport-header bugs.
- The code only handles IPv6 skbs. Non-IPv6 packets on an RPL lwt route return errors and are dropped by the lwt callbacks.

## Test/Build Signals

- Build coverage requires `CONFIG_IPV6` lwtunnel support and the RPL tunnel attribute definitions.
- Netlink tests should verify missing SRH rejection, non-IPv6 family rejection, compressed configured SRH rejection, multicast final segment rejection, segment length mismatch rejection, and loop detection.
- Packet tests should verify inline SRH insertion, destination rewrite to the first segment, preservation of the old destination as the final segment, correct `payload_len`, `nexthdr`, transport header, and checksum adjustment.
- Route-cache tests should cover cache hit, cache miss, lwt loop avoidance, input-side no-reference dst forcing, route errors, and skb drop behavior.
- Dump/compare tests should verify that route dumps reproduce the exact configured SRH and that routes with different SRH byte content do not compare equal.
