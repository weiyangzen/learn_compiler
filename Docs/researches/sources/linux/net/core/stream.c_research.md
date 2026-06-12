# Research: sources/linux/net/core/stream.c

## Purpose

`stream.c` provides generic helpers for stream-oriented sockets. These helpers are shared by protocols with TCP-like send/receive behavior and cover write-space wakeups, waiting for connect completion, waiting for close completion, waiting for send memory, translating stream send errors, and killing stream queues during teardown.

## Important APIs/Data Structures

Exported APIs are `sk_stream_wait_connect`, `sk_stream_wait_close`, `sk_stream_wait_memory`, `sk_stream_error`, and `sk_stream_kill_queues`. `sk_stream_write_space` is also a significant callback implementation even though it is not explicitly exported in the viewed code.

The functions manipulate `struct sock`, `struct socket`, `struct socket_wq`, wait queues from `sk_sleep(sk)`, socket flags such as `SOCK_NOSPACE` and `SOCKWQ_ASYNC_NOSPACE`, stream states represented by TCP state masks, and skb queues including `sk_receive_queue`, `sk_error_queue`, and `sk_write_queue`.

## Control Flow

`sk_stream_write_space` checks whether the stream is writable, clears `SOCK_NOSPACE`, wakes poll waiters for output readiness, and sends async wakeups unless the send side is shut down. `sk_stream_wait_connect` loops while a socket is still in SYN states, checking socket errors, timeout, and signals, then waits until state changes to established/close-wait or an error occurs.

`sk_stream_wait_close` waits for FIN/closing/last-ack states to end when a nonzero timeout is provided. `sk_stream_wait_memory` installs a wait entry, marks async no-space state, checks errors/shutdown/timeout/signals, sets `SOCK_NOSPACE`, waits for memory or state changes, and adjusts timeout handling around a randomized VM wait. `sk_stream_error` maps `-EPIPE` to a pending socket error when available and sends `SIGPIPE` unless `MSG_NOSIGNAL` is set. `sk_stream_kill_queues` purges receive and error queues, asserts write queue and write-memory accounting are empty, and performs final memory reclaim.

## Dependencies

The file depends on core socket helpers from `<net/sock.h>`, scheduler/signal wait helpers, TCP state constants, poll event bits, and skb queue operations. It assumes callers hold the socket lock where documented, especially `sk_stream_wait_connect` and normal stream send paths.

## Integration Points

Protocol implementations can use these helpers to implement common sendmsg/connect/close behavior without duplicating wait and wakeup logic. `sock.c` memory helpers and protocol send paths interact with the same socket flags and wait queues. The write-space callback is suitable for `sk->sk_write_space` in stream protocols.

## Risks

The risk is missed wakeups or incorrect timeout accounting. The no-space flags are part of poll behavior: returning `-EAGAIN` must leave enough state for a later `EPOLLOUT` event. Signal handling must return the correct interrupted errno based on timeout mode. Queue teardown assumes no backlog and no write queue remain; if a protocol calls `sk_stream_kill_queues` too early, warnings expose leaked or still-owned buffers.

## Test/Build Signals

Runtime signals include nonblocking connect returning `-EAGAIN`, signal interruption behavior, `SIGPIPE` delivery for stream send failures without `MSG_NOSIGNAL`, poll wakeups after send buffer space returns, and teardown warnings for non-empty queues or `sk_wmem_queued`. Build coverage is generic networking core plus stream protocol users that link against the exported symbols.
