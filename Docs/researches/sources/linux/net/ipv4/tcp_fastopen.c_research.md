# Research: sources/linux/net/ipv4/tcp_fastopen.c

## Purpose
`tcp_fastopen.c` implements TCP Fast Open server and client support. It manages Fast Open cookie keys, validates or generates cookies, creates child sockets from SYN data before the three-way handshake completes, queues SYN payload data, handles Fast Open request lifetime, and detects middlebox blackholes that require active TFO backoff.

## Important APIs/data structures
- `reqsk_fastopen_remove()` detaches child sockets from their Fast Open request sockets and manages listener queue accounting.
- `tcp_fastopen_context` objects hold primary and optional backup SipHash keys and are RCU-freed.
- Key APIs include `tcp_fastopen_init_key_once()`, `tcp_fastopen_reset_cipher()`, `tcp_fastopen_get_cipher()`, `tcp_fastopen_destroy_cipher()`, and `tcp_fastopen_ctx_destroy()`.
- Cookie helpers include `__tcp_fastopen_cookie_gen_cipher()`, `tcp_fastopen_cookie_gen()`, and `tcp_fastopen_cookie_gen_check()`.
- Server path APIs include `tcp_try_fastopen()`, `tcp_fastopen_create_child()`, `tcp_fastopen_add_skb()`, and queue admission helpers.
- Client path APIs include `tcp_fastopen_cookie_check()`, `tcp_fastopen_defer_connect()`, and blackhole disable/detect helpers.

## Control flow
On the server side, `tcp_try_fastopen()` checks sysctl enablement, SYN data or cookie request presence, and Fast Open queue capacity. If no-cookie mode is allowed or a supplied cookie validates, it creates a child socket via the address-family `syn_recv_sock()` callback, marks request-sock Fast Open ownership, starts the retransmission timer, initializes the transfer state, and queues SYN payload with `tcp_fastopen_add_skb()`. If only a cookie is requested or validation fails, it returns an updated cookie for the SYN-ACK but no child. Key reset creates a new context, publishes it through RCU-protected xchg, and frees the old context after a grace period. On the client side, cookie checks consult the destination cache and sysctl no-cookie policy; deferred connect holds SYN until first write when a cookie is available.

## Dependencies
The implementation depends on TCP request sockets, accept queues, RCU, SipHash, random key generation, dst metrics, net namespace IPv4 sysctls, busy-poll/NAPI marking, TCP timers, ECN-independent Fast Open flags in `struct tcp_sock`, and Linux MIB statistics.

## Integration points
The server handshake path calls `tcp_try_fastopen()` while processing SYNs. Accept and request-sock cleanup paths call `reqsk_fastopen_remove()`. Sysctl/key-management paths use the cipher reset/get/destroy APIs. Client connect paths call `tcp_fastopen_cookie_check()` and `tcp_fastopen_defer_connect()`. Retransmission and out-of-order receive paths call blackhole detection helpers to globally pause active TFO when middleboxes appear to drop Fast Open traffic.

## Risks
Request-sock lifetime is subtle because Fast Open children can need their request socket before the handshake finishes while listeners also keep accept-queue references. Queue accounting under `fastopenq->lock` must remain balanced, especially for RST defense entries retained for 60 seconds. RCU key replacement must avoid exposing freed cookie keys. Blackhole detection intentionally disables active TFO globally per net namespace, so false positives can reduce performance.

## Test/build signals
Build coverage should include TCP Fast Open enabled for client and server paths, IPv4 and IPv6 cookie generation, and key reset/get sysctl paths. Runtime tests should cover cookie request, valid primary cookie, valid backup cookie, no-cookie modes, SYN data queuing with FIN, queue overflow/RST-defense behavior, deferred connect, active blackhole timeout escalation, and context destruction under RCU debugging.
