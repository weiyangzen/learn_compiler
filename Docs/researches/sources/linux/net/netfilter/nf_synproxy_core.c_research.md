# Research: sources/linux/net/netfilter/nf_synproxy_core.c

## Purpose
`nf_synproxy_core.c` provides the shared SYNPROXY implementation used by netfilter IPv4 and IPv6 hooks. It parses and builds TCP options, encodes selected client capabilities into timestamp cookies, validates SYN cookie ACKs, synthesizes handshake packets toward clients and servers, adjusts TCP timestamps and sequence numbers after proxy handoff, maintains per-net/per-CPU state, and registers protocol-specific hook paths.

## Important APIs/Data Structures
- `unsigned int synproxy_net_id` is the per-net namespace identifier exported for SYNPROXY users.
- `struct synproxy_options` carries parsed or generated TCP option state including MSS, timestamp values, window scale, SACK-permitted, ECN, and encoded MSS.
- `struct synproxy_net` stores the per-net conntrack template, per-CPU stats, and IPv4/IPv6 hook reference counts.
- `struct nf_conn_synproxy` is the conntrack extension used to remember proxied initial sequence numbers and timestamp offset state.
- `synproxy_parse_options()` extracts TCP MSS, window scale, timestamp, and SACK-permitted options from a packet.
- `synproxy_build_options()` and `synproxy_options_size()` construct aligned TCP option blocks for generated packets.
- `synproxy_init_timestamp_cookie()` and `synproxy_check_timestamp_cookie()` encode and recover client option bits in timestamp low bits.
- `ipv4_synproxy_hook()` and `ipv6_synproxy_hook()` are the exported hook callbacks that handle the proxied handshake state machine.
- `nf_synproxy_ipv4_init()`/`fini()` and `nf_synproxy_ipv6_init()`/`fini()` reference-count hook registration per network namespace.

## Control Flow
Per-net initialization allocates a conntrack template in the default zone, attaches sequence-adjustment and synproxy extensions, marks the template confirmed, allocates per-CPU stats, and creates `/proc/net/stat/synproxy` when procfs is enabled. Per-net exit drops the template, removes procfs state, and frees stats. Module init and exit register and unregister these per-net operations.

TCP option parsing starts from the transport header offset and copies the option area through `skb_header_pointer()`. It walks options defensively, accepting EOL, skipping NOPs, validating lengths, and recording supported options. Option generation writes aligned 32-bit words after the TCP header in the same order used by generated SYN, SYN-ACK, and ACK packets.

For IPv4, generated packets are built by `synproxy_build_ip()` plus protocol-specific send helpers. Client-facing SYN-ACKs use IPv4 SYN cookie sequence generation. Server-facing SYNs use a conntrack template and encode the proxy's initial sequence number in `ack_seq` for later hook recovery. Server ACKs and client ACKs complete each side of the split handshake. IPv6 mirrors the same flow with IPv6 header construction, IPv6 cookie helpers, IPv6 route lookup, and `ip6_local_out()`.

The IPv4 and IPv6 hook state machines first require a conntrack entry with a synproxy extension and skip loopback/non-TCP packets. In `TCP_CONNTRACK_SYN_SENT`, a valid original-direction ACK without SYN is treated as the client cookie ACK; successful cookie validation sends a server SYN and steals the skb. A server SYN-ACK in `TCP_CONNTRACK_SYN_RECV` records timestamp offset, strips non-forwarded option bits, sends an ACK to the server, initializes sequence adjustment, sends an ACK to the client, consumes the original packet, and returns `NF_STOLEN`. Other packets are timestamp-adjusted in place before being accepted.

## Dependencies
The file depends on TCP core helpers, IPv4 and IPv6 netfilter hooks, conntrack core, conntrack events, conntrack extensions, sequence adjustment, SYNPROXY conntrack extension state, conntrack zones, procfs sequence files, per-net namespace infrastructure, per-CPU stats, skb allocation/routing, XFRM lookup for IPv6, and SYN cookie helpers for both address families. IPv6 code is conditional on `CONFIG_IPV6`, while procfs exposure is conditional on `CONFIG_PROC_FS`.

## Integration Points
- nftables and other SYNPROXY front ends initialize protocol hooks through `nf_synproxy_ipv4_init()` and `nf_synproxy_ipv6_init()`.
- Conntrack uses the per-net template created here for synthetic server SYN packets before a full real connection exists.
- `nf_conntrack_event_cache()` publishes SYNPROXY and sequence-adjustment state changes to conntrack event listeners.
- `/proc/net/stat/synproxy` exposes per-CPU counters for received SYNs, valid/invalid cookies, retransmitted cookies, and reopened connections.
- Generated packets are emitted through `ip_local_out()` for IPv4 and `ip6_local_out()` for IPv6 after route or destination setup.

## Risks
The handshake code is stateful and relies on exact TCP state, direction, sequence, acknowledgment, and timestamp relationships. Timestamp cookie encoding consumes low timestamp bits for window scale, SACK, and ECN flags; mistakes in encode/decode would silently alter negotiated capabilities. Generated packet construction must size option blocks correctly and set checksum offload metadata. IPv6 send paths have additional route and XFRM failure points. The hook reference counters must remain balanced, because hooks are registered only on the transition from zero to one and unregistered only when the count returns to zero. `synproxy_tstamp_adjust()` mutates skb data and checksums in place, so malformed TCP option lengths or unwritable skb data must return failure rather than corrupting packets.

## Test/Build Signals
Build coverage should include core SYNPROXY, procfs on and off, and IPv6 enabled and disabled. Runtime tests should cover option parsing edge cases, generated SYN-ACK/SYN/ACK packets, IPv4 and IPv6 cookie validation failures and successes, timestamp-cookie feature recovery, sequence-adjustment initialization on server SYN-ACK, timestamp adjustment in both directions, reopened connections from close state, hook reference-count registration/unregistration, and procfs stat output. Useful observable counters are `cookie_invalid`, `cookie_valid`, `cookie_retrans`, and `conn_reopened`.
