# Research: sources/linux/net/ipv4/ip_options.c

## Purpose

`ip_options.c` parses, validates, constructs, echoes, fragments, forwards, undoes, and receives IPv4 header options. It supports source route options, record route, timestamps, Router Alert, CIPSO, and privileged security options. It mutates option bytes when recording addresses/timestamps, emits ICMP parameter problem errors on malformed received options, and handles source-route rerouting for inbound packets.

## Important APIs/Data Structures

- Public APIs include `ip_options_build()`, `__ip_options_echo()`, `ip_options_fragment()`, `__ip_options_compile()`, `ip_options_compile()`, `ip_options_undo()`, `ip_options_get()`, `ip_forward_options()`, and `ip_options_rcv_srr()`.
- `struct ip_options` records option offsets, option length, first-hop address, nexthop, strict-route flag, change flags, Router Alert flag, and need-address/need-time markers for RR/TS.
- `struct ip_options_rcu` stores socket-owned compiled options plus padded option bytes.
- Important option constants are `IPOPT_SSRR`, `IPOPT_LSRR`, `IPOPT_RR`, `IPOPT_TIMESTAMP`, `IPOPT_RA`, `IPOPT_CIPSO`, `IPOPT_END`, and `IPOPT_NOOP`.

## Control Flow

- `ip_options_build()` copies precompiled socket options into an outgoing IP header, fills final destination into source-route options, records route source addresses when needed, writes timestamps, and stores the compiled options in `IPCB(skb)`.
- `__ip_options_echo()` builds reply options from a received packet: it copies RR/TS/CIPSO, reverses source-route entries, handles prespecified timestamps, pads to a 4-byte boundary, and records the first-hop address for replies.
- `ip_options_fragment()` rewrites non-copied options to NOPs in non-first fragments and clears transient RR/TS state.
- `__ip_options_compile()` scans option bytes from an skb or socket buffer, validates lengths/pointers, records offsets, mutates RR/TS fields for received skbs with route context, validates source routes and CIPSO, enforces `CAP_NET_RAW` for locally supplied sensitive/unknown options, and reports the byte offset of malformed options through `info`.
- `ip_options_compile()` wraps compile and sends ICMP Parameter Problem for malformed received options.
- `ip_options_get()` allocates a padded `ip_options_rcu`, copies user socket option bytes, compiles them without an skb, and replaces the caller's option pointer.
- `ip_forward_options()` updates RR/source-route/timestamp data during forwarding and recomputes the IP checksum if options changed.
- `ip_options_rcv_srr()` validates and processes received strict/loose source route. It rejects non-host packets, enforces local-route expectations, iteratively routes each local next hop, marks the next non-local hop in `opt->nexthop`, and updates `iph->daddr` for loopback-forward cases.

## Dependencies

- Depends on IPv4 routing (`skb_rtable()`, `ip_route_input()`, `ip_rt_get_source()`), FIB special-destination computation, ICMP parameter problem generation, capability checks in the network namespace user namespace, CIPSO validation, skb dst reference stealing/restoring, and IP checksum update helpers.

## Integration Points

- `ip_input.c` calls `ip_options_compile()` and `ip_options_rcv_srr()` for inbound options before routing/forwarding finalization.
- `ip_forward.c` calls `ip_forward_options()` immediately before output.
- Output paths call `ip_options_build()` for socket options and `ip_options_fragment()` when fragmenting.
- Reply paths use `__ip_options_echo()` to invert source routes and preserve relevant RR/TS/CIPSO options.
- Socket option handling uses `ip_options_get()` to validate and store user-provided options.

## Risks

- Option pointer/length validation is critical; malformed lengths or offsets must produce ICMP errors or `EINVAL` without out-of-bounds reads.
- Source route processing changes routing and packet destination state. It must respect interface source-route policy and restore dst references correctly on failed route lookups.
- Compile can mutate option bytes by recording addresses/timestamps; callers need a writable skb, which is handled by `ip_input.c` before compile.
- `ip_options_undo()` must reverse only mutations done during compile for socket options; divergence can corrupt stored options.
- Privileged option acceptance depends on `CAP_NET_RAW`; bypassing this check would allow unprivileged security/source-routing option use.

## Test/Build Signals

- Runtime tests should cover valid and invalid RR, TS modes, strict/loose source route, Router Alert, CIPSO validation failure/success, socket `IP_OPTIONS`, forwarding option updates, fragmentation option copying, and ICMP Parameter Problem offsets.
- Build coverage should include CIPSO, routing/FIB, ICMP, and capability/user namespace support.
- Useful signals are packet header checksum changes, ICMP parameter problem messages, route changes from SRR, and successful option padding/alignment to 4-byte boundaries.
