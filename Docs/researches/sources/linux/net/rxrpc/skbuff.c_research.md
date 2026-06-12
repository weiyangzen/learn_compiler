# Research: sources/linux/net/rxrpc/skbuff.c

## Purpose
This file centralizes RxRPC sk_buff accounting and trace instrumentation. It records skb allocation, observation, reference acquisition, release, and queue purging.

## Important APIs/Data Structures
- `rxrpc_new_skb()` notes a newly allocated or received skb.
- `rxrpc_see_skb()` traces an skb seen in a queue or buffer without changing ownership.
- `rxrpc_get_skb()` increments RxRPC skb accounting and takes an skb reference.
- `rxrpc_free_skb()` decrements accounting and consumes the skb.
- `rxrpc_purge_queue()` drains a `struct sk_buff_head`.
- `rxrpc_n_rx_skbs` is selected by `select_skb_count()` as the current accounting counter.

## Control Flow
Each public helper updates or reads the selected atomic counter, emits `trace_rxrpc_skb()` with the skb refcount and reason, then performs the corresponding skb reference operation when needed. Queue purge repeatedly dequeues skbs and consumes each one through the same accounting pattern.

## Dependencies
The file depends on Linux skbuff primitives, atomic counters, RxRPC trace reason enums, and `ar-internal.h`.

## Integration Points
All RxRPC receive and queue-management code can call these wrappers instead of raw skb ref/free calls, producing consistent tracepoints and leak/accounting visibility.

## Risks
The accounting is only correct if all RxRPC skb ownership transitions use these helpers consistently. `select_skb_count()` currently maps every skb to one counter, so future split accounting would need careful call-site review.

## Test/Build Signals
Build coverage is tied to AF_RXRPC. Runtime signals are tracepoint balance and `rxrpc_n_rx_skbs` returning to expected values after call teardown, error paths, and queue purges.
