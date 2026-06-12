# Research: sources/linux/include/net/tcp_ao.h

## Purpose
Defines TCP Authentication Option state, key layout, helper functions, and enabled/disabled stubs for RFC5925-style TCP-AO support.

## Important APIs/data structures
Key data structures are `union tcp_ao_addr`, `struct tcp_ao_hdr`, `struct tcp_ao_counters`, `struct tcp_ao_key`, `struct tcp_ao_info`, `struct tcp4_ao_context`, and `struct tcp6_ao_context`. Helpers compute MAC length, option length, aligned length, digest size, key allocation size, and traffic-key offsets. Main APIs include transmit and inbound hash functions, option parsing, key lookup, key copying for child sockets, traffic-key calculation, SNE computation, reset preparation, IPv4/IPv6 AO hashing and lookup, established/connect/time-wait hooks, syncookie handling, repair gets/sets, and `tcp_do_parse_auth_options()`.

## Control flow
When `CONFIG_TCP_AO` is enabled, sockets maintain `tcp_ao_info` with key lists, current/rnext key caches, counters, initial sequence numbers, and send/receive SNE values. Output paths choose a key, calculate or use traffic keys, emit AO, and hash the skb/header. Input paths parse authentication options, look up keys by address/family/key IDs, validate MACs, update counters, and enforce AO-required policy. Disabled builds return harmless stubs or `-ENOPROTOOPT`.

## Dependencies
Depends on TCP UAPI AO constants, IPv4/IPv6 address types, RCU, hlist, refcounting, atomics, static keys, TCP states, skb drop reasons, and TCP signature pool crypto support declared in `tcp.h`.

## Integration points
Integrated with TCP option parsing, TCP MD5 static-key coexistence, SYN/SYNACK processing, established sockets, time-wait sockets, syncookies, TCP repair, reset generation, and IPv4/IPv6-specific hashing.

## Risks
Traffic-key sizing uses a flexible array containing receive and send keys, so digest-size math must remain exact. `current_key` and `rnext_key` have lockless access rules requiring `READ_ONCE()`/`WRITE_ONCE()`. SNE calculation protects against replay across sequence wrap and must use the right basis for request, full, and time-wait sockets. Disabled stubs must preserve callers' behavior.

## Test/build signals
Build coverage comes from `CONFIG_TCP_AO`, `CONFIG_TCP_MD5SIG`, and IPv6 combinations. Runtime signals include AO key add/delete/get, established and handshake authentication, key rollover, SNE wrap tests, reset hashing, syncookie interactions, repair operations, and negative tests for missing or bad keys.
