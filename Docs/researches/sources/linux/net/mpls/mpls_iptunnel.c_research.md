# Research: sources/linux/net/mpls/mpls_iptunnel.c

## Purpose

`mpls_iptunnel.c` implements MPLS lightweight tunnel encapsulation for IP routes. It lets IPv4/IPv6 routes attach an MPLS label stack and transmit IP packets as MPLS frames through the LWT infrastructure.

## Important APIs/Data Structures

- `mpls_iptunnel_policy` validates nested LWT attributes for destination labels and optional TTL.
- `struct mpls_iptunnel_encap` is the tunnel state payload allocated inside `struct lwtunnel_state`.
- `mpls_build_state()` parses netlink attributes and constructs LWT state.
- `mpls_xmit()` pushes MPLS labels and transmits through IPv4/IPv6 neighbour resolution.
- `mpls_fill_encap_info()`, `mpls_encap_nlsize()`, and `mpls_encap_cmp()` support route dumps and route comparison.
- `mpls_iptun_ops` registers the LWT encap operations for `LWTUNNEL_ENCAP_MPLS`.

## Control Flow

Route configuration calls `mpls_build_state()`, which parses nested attributes, requires `MPLS_IPTUNNEL_DST`, counts and validates labels with `nla_get_labels()`, allocates a variable-sized LWT state, copies labels, interprets TTL zero as propagation from the IP header, and marks the state as `LWTUNNEL_STATE_XMIT_REDIRECT`.

Transmit enters `mpls_xmit()`. It resolves the output device from `skb_dst()`, rejects unusable devices, missing LWT state, and LRO skbs, then selects TTL from the tunnel setting, namespace default, or IP header. It checks MPLS headroom against the output MTU, expands skb headroom, stores the inner protocol/header, pushes the MPLS stack, marks `ETH_P_MPLS_UC`, writes labels from bottom to top with the correct bottom-of-stack bit, updates MPLS output stats, and sends through ARP or ND based on route gateway family. Errors increment MPLS device `tx_errors` when possible and drop the skb.

## Dependencies

The file depends on LWT tunnel APIs, MPLS label netlink helpers from `af_mpls.c`, `internal.h`, IPv4 route and IPv6 route structures, neighbour transmit APIs, skb headroom/csum helpers, and per-net MPLS TTL sysctls.

## Integration Points

It registers `LWTUNNEL_ENCAP_MPLS` so rtnetlink route operations can attach MPLS encap state. It relies on `mpls_output_possible()`, `mpls_dev_mtu()`, `mpls_pkt_too_big()`, and `mpls_stats_inc_outucastpkts()` from the core MPLS module. It has a soft dependency on `mpls_gso` for offload handling of encapsulated packets.

## Risks

The TTL policy combines route-specific and namespace defaults; misconfiguration changes hop-limit behavior. MTU checks subtract the new label-stack size and must avoid underflow-like assumptions. Gateway family handling includes IPv4-mapped IPv6 gateways for 6PE. A route without a valid neighbour path drops after labels have been pushed. Label arrays are bounded by `MAX_NEW_LABELS`, but route state allocation still depends on user-provided label count.

## Test/Build Signals

Build with MPLS routing and LWT support. Runtime signals include `ip route add ... encap mpls ...`, route dump round-trips of labels and TTL, IPv4 and IPv6 payload encapsulation, TTL propagation and fixed TTL cases, GSO traffic through MPLS encap, MTU drop behavior, and output stats/error increments on MPLS devices.
