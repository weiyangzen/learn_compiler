# Research: sources/linux/net/xfrm/espintcp.c

## Purpose
`espintcp.c` implements the TCP ULP named `espintcp`, which multiplexes ESP-in-TCP traffic and non-ESP/IKE data over an established TCP socket. ESP frames are reinjected into XFRM receive handling, while non-ESP marker frames are queued for userspace reads.

## Important APIs/data structures
- `espintcp_init()` builds protocol/ops wrappers around TCP and registers the ULP with `tcp_register_ulp()`.
- `espintcp_init_sk()` allocates `struct espintcp_ctx`, initializes `strparser`, queues, work, and replaces socket callbacks/proto ops.
- `espintcp_recvmsg()` reads non-ESP frames from `ctx->ike_queue`.
- `espintcp_sendmsg()` builds framed non-ESP messages with a two-byte length prefix and sends through TCP.
- `espintcp_queue_out()` and `espintcp_push_skb()` queue or push ESP skbs for transmission.
- `tcp_is_ulp_esp()` identifies sockets using the ESP-in-TCP proto wrappers.

## Control flow
Receive data enters `espintcp_data_ready()`, which drives `strparser`. `espintcp_parse()` reads the two-byte frame length, and `espintcp_rcv()` trims the frame, drops keepalives, checks the non-ESP marker, then either queues IKE/non-ESP data or calls `xfrm4_rcv_encap()`/`xfrm6_rcv_encap()` for ESP payloads. Sendmsg copies the length prefix and userspace data into `sk_msg`, while ESP skbs are sent by the partial-message machinery and resumed from write-space work.

## Dependencies
This file depends on TCP ULP support, `strparser`, skmsg scatterlists, XFRM IPv4/IPv6 receive encapsulation, ESP framing definitions, socket memory accounting, and workqueues. IPv6 handling is conditional on `CONFIG_IPV6`.

## Integration points
It integrates with TCP through `struct tcp_ulp_ops`, with XFRM through ESP encapsulated receive functions, and with userspace through the socket `sendmsg`, `recvmsg`, and `poll` replacements. It preserves original socket callbacks and destructors to remain layered on top of TCP.

## Risks
Frame parsing and skb trimming errors can misclassify ESP versus non-ESP traffic. Partial sends are stateful in `ctx->partial`; write-space and close paths must not leak skbs or skmsg pages. The ULP rejects sockets with existing `sk_user_data`, so sockmap and other users can conflict. IPv6 proto wrapping is protected by a mutex and must remain consistent with TCP's base ops.

## Test/build signals
Build with `CONFIG_XFRM_ESPINTCP` and IPv4-only and IPv6-capable configurations. Runtime signals include successful ULP attach, TCP-framed IKE reads, ESP frames reaching XFRM input, keepalive frame drops, nonblocking send behavior, queue backpressure returning `-ENOBUFS`/`-EAGAIN`, and clean close/release with queued messages.
