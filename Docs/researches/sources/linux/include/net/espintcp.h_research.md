# Research: sources/linux/include/net/espintcp.h

## Purpose
`espintcp.h` declares support for ESP-in-TCP encapsulation as a TCP upper-layer protocol.

## Important APIs/data structures
APIs include `espintcp_init`, `espintcp_push_skb`, `espintcp_queue_out`, `tcp_is_ulp_esp`, and `espintcp_getctx`. Data structures include `struct espintcp_msg` and `struct espintcp_ctx`, which contains a `strparser`, IKE and output queues, partial send state, saved socket callbacks, work item, and TX state.

## Control flow
Initialization registers the ULP. Once attached to a TCP socket, the context parses incoming framed ESP/IKE data with strparser, queues outbound skbs, preserves original socket callbacks, and schedules work for transmission.

## Dependencies
It depends on TCP `inet_connection_sock`, strparser, sk_msg, sk_buff queues, workqueues, and socket callback conventions.

## Integration points
It integrates IPsec ESP encapsulation with TCP sockets and IKE/ESP demultiplexing over a stream transport.

## Risks
ULP context access assumes `icsk_ulp_data` contains `espintcp_ctx`. Stream parsing must handle partial messages, queue ordering, and callback restoration. The comment notes RCU is only needed for diagnostic access.

## Test/build signals
Build coverage comes from ESP-in-TCP/XFRM users. Runtime tests should cover ULP attach/detach, partial frame parsing, outbound queueing, IKE queue handling, and callback restoration on socket teardown.
