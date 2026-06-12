# Research: sources/linux/net/ipv4/ip_forward.c

## Purpose

`ip_forward.c` implements IPv4 forwarding after routing has selected an output route. It validates that a packet is forwardable, enforces XFRM policy, processes Router Alert packets, checks TTL and strict source route constraints, handles PMTU/DF failures, updates forwarding statistics and priority, generates ICMP redirects/errors, runs the forward netfilter hook, and sends the packet through `dst_output()`.

## Important APIs/Data Structures

- Main entry point is `ip_forward(struct sk_buff *skb)`.
- Local helpers are `ip_exceeds_mtu()` and `ip_forward_finish()`.
- Important state lives in `struct sk_buff`, `struct iphdr`, `struct rtable`, `struct ip_options` in `IPCB(skb)->opt`, and per-net IPv4 sysctls/stat counters.
- Drop accounting uses `SKB_DR(reason)` and `kfree_skb_reason()`.

## Control Flow

- `ip_forward()` rejects non-host packets, skbs already attached to a socket, LRO skbs, and packets failing `xfrm4_policy_check()` for forward policy.
- Router Alert packets are offered to `ip_call_ra_chain()` before normal forwarding; if consumed, forwarding returns success.
- The function prepares checksum state, checks TTL before decrementing, verifies XFRM route forwarding, validates strict source routing against gateway use, and increments `OUTFORWDATAGRAMS`.
- PMTU handling calls `ip_dst_mtu_maybe_forward()` and `ip_exceeds_mtu()`. If DF prevents forwarding, it increments `FRAGFAILS`, sends ICMP Fragmentation Needed with the MTU, records `PKT_TOO_BIG`, and drops.
- Before mutating TTL/options, it ensures the skb is writable with `skb_cow()`. Then it decrements TTL, sends redirects when requested and safe, optionally maps TOS to skb priority, and invokes `NF_INET_FORWARD`.
- `ip_forward_finish()` handles switchdev-offloaded L3 forwarding by consuming the skb, applies forwarding IP options, clears timestamps, and calls `dst_output()`.

## Dependencies

- Depends on IPv4 route state, XFRM policy and route checks, netfilter IPv4 hooks, ICMP generation, IP option forwarding, checksum helpers, skb copy-on-write, switchdev offload marks, and per-net IPv4 sysctls/stat macros.

## Integration Points

- Called through IPv4 route input when `dst_input()` selects forwarding rather than local delivery.
- Hands packets to netfilter `NF_INET_FORWARD` and then to `dst_output()` for output path processing.
- Uses `ip_call_ra_chain()` from `ip_input.c` and `ip_forward_options()` from `ip_options.c`.
- Interacts with routing by consuming `skb_rtable()`, output device information, redirect flags, and PMTU values.

## Risks

- TTL must be decremented only after the skb is writable; changing the order can mutate shared packet data.
- PMTU logic must honor original fragment maximum size, DF, `ignore_df`, and GSO validation to avoid oversized DF forwarding or unnecessary drops.
- Redirect generation is guarded by no source-route and no security path; relaxing these checks can produce invalid redirects.
- Router Alert consumers may defragment and consume the skb, so later code must not assume ownership after `ip_call_ra_chain()` returns true.

## Test/Build Signals

- Runtime tests should cover ordinary forwarding, TTL expiry, strict route failure, DF/PMTU ICMP generation, GSO packets, ICMP redirects, Router Alert sockets, XFRM forward policy drops, and netfilter accept/drop behavior.
- Useful counters are `IPSTATS_MIB_OUTFORWDATAGRAMS`, `IPSTATS_MIB_FRAGFAILS`, `IPSTATS_MIB_INHDRERRORS`, and skb drop reasons `PKT_TOO_BIG`, `IP_INHDR`, and XFRM policy drops.
