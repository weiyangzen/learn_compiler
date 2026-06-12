# Research: sources/linux/net/sched/sch_frag.c

## Purpose
`sch_frag.c` provides `sch_frag_xmit_hook()`, a qdisc transmit helper that fragments packets when traffic control metadata requests an MRU smaller than the skb length. It is not a standalone qdisc; it is an exported hook for sched/action paths that need software fragmentation before final xmit.

## Important APIs/Data Structures
`struct sch_frag_data` is per-CPU scratch storage protected by a local BH lock. It saves the original dst reference, qdisc skb control block, inner protocol, VLAN tag/protocol, L2 header bytes, L2 length, and final transmit callback.

`sch_frag_xmit_hook()` is the exported API. It checks `tc_skb_cb(skb)->mru` and either calls the supplied `xmit()` directly or fragments with `sch_fragment()`.

`sch_frag_dst_ops` provides a temporary dst with an MTU callback returning `dst->dev->mtu`, used while invoking IPv4/IPv6 fragmentation code.

## Control Flow
The hook reads MRU from the TC skb control block. If MRU is zero or the skb length fits within MRU plus hard-header length, it directly calls `xmit`.

For oversized IPv4 or IPv6 packets, `sch_fragment()` validates the L2 header length, locks per-CPU state, snapshots qdisc and L2 metadata, strips the L2 header from the skb, installs a temporary route/dst with the output device MTU, sets the IP fragmentation max size, and calls `ip_do_fragment()` or `ip6_fragment()` with `sch_frag_xmit()` as the fragment output callback.

`sch_frag_xmit()` restores the saved dst, qdisc skb control block, inner protocol, VLAN tag state, and MAC header on each generated fragment before forwarding it to the original `xmit` callback.

## Dependencies
The file depends on VLAN helpers, qdisc skb control block definitions, dst and route primitives, IPv4 and IPv6 fragmentation APIs, local locks, and TC skb metadata.

## Integration Points
The exported `sch_frag_xmit_hook()` is available to other scheduler/action code through `EXPORT_SYMBOL_GPL`. It expects callers to provide the final skb transmit function and to have populated `tc_skb_cb(skb)->mru` when fragmentation is required.

It integrates with IPv4 via `ip_do_fragment()` and `IPCB(skb)->frag_max_size`, and with IPv6 via `ip6_fragment()` and `IP6CB(skb)->frag_max_size`.

## Risks
Only L2 headers up to `VLAN_ETH_HLEN` are supported; larger headers cause a ratelimited warning and the skb is freed. Unsupported protocols are also warned and freed.

Per-CPU scratch state assumes fragmentation callbacks run within the protected local lock region. Metadata restoration must stay complete: losing qdisc cb, dst, VLAN, or MAC header state would break later TC accounting or device transmit. Error handling drops ownership of the original skb on failure, so callers must not reuse it.

## Test/Build Signals
Build signals include successful compilation of the exported GPL hook with IPv4 and IPv6 route headers. Runtime signals include MRU-triggered fragmentation for IPv4 and IPv6 packets, direct xmit when no fragmentation is needed, preserved VLAN/qdisc metadata on fragments, warnings for unsupported protocols or long L2 headers, and no leaks or double frees when `ip_do_fragment()`/`ip6_fragment()` fails.
