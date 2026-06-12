# Research: sources/linux/net/ipv6/ioam6_iptunnel.c

## Purpose
`ioam6_iptunnel.c` implements the IPv6 IOAM lightweight tunnel encapsulation type. It parses route netlink attributes into an `lwtunnel_state`, inserts IOAM Hop-by-Hop options inline or through IPv6-in-IPv6 encapsulation, fills trace data, and serializes the LWT state back to netlink.

## Important APIs/Data Structures
`struct ioam6_lwt` is the LWT private state: destination cache, insertion frequency, packet counter, mode, optional tunnel source, tunnel destination, and prepared IOAM encapsulation bytes. `struct ioam6_lwt_encap` contains the Hop-by-Hop header, padding, IOAM option header, and trace header.

The main LWT operations are `ioam6_build_state()`, `ioam6_output()`, `ioam6_destroy_state()`, `ioam6_fill_encap_info()`, `ioam6_encap_nlsize()`, and `ioam6_encap_cmp()`, registered by `ioam6_iptunnel_init()`.

## Control Flow
State build parses nested IOAM tunnel attributes, validates frequency `k/n`, mode, source/destination requirements, and trace header fields. It allocates an LWT state sized for aligned trace data, initializes a destination cache and a fake `null_dst`, prepares Hop-by-Hop and IOAM headers, copies the trace header, and inserts padding when needed.

Output first filters by frequency using an atomic packet counter. It retrieves or computes a cached destination. Inline mode inserts a Hop-by-Hop header into the existing IPv6 packet unless one already exists. Encap mode prepends a new IPv6 header plus IOAM Hop-by-Hop option, using configured or selected tunnel source and destination. Auto mode chooses inline for locally generated packets and encapsulation for transit packets.

After transformation, `ioam6_do_fill()` finds the namespace by trace namespace id and calls `ioam6_fill_trace_data()`. If no route cache exists, `ioam6_output()` resolves a new route, caches either the route or a fake destination to avoid reference loops, and dispatches through `dst_output()` or the original LWT output.

## Dependencies
This file depends on LWT tunnel core, IPv6 route lookup/output, destination cache helpers, skb headroom manipulation, IOAM namespace/trace helpers from `ioam6.c`, and netlink policy validation.

## Integration Points
Route configuration uses `LWTUNNEL_ENCAP_IOAM6`. Packet output integrates with the route's `lwtstate->orig_output`. Namespace lookup and trace filling integrate with the IOAM generic subsystem.

## Risks
Inline insertion is skipped when a Hop-by-Hop header already exists, which is important for RFC behavior but can surprise tests expecting insertion. Destination cache reference-loop avoidance uses a fake `dst_entry`; refcount assumptions must stay intact. Header length and padding calculations must remain aligned to IPv6 extension-header rules. Frequency counters are atomic but wrap naturally.

## Test/Build Signals
Build signals require `CONFIG_IPV6_IOAM6_LWTUNNEL`. Runtime signals include `ip -6 route` LWT creation with valid/invalid attributes, inline/encap/auto output, route cache reuse, frequency filtering, namespace-driven trace filling, and correct netlink dump/compare behavior for routes.
