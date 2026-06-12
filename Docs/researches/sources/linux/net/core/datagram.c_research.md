# Research: sources/linux/net/core/datagram.c

## Purpose

This file provides generic datagram socket helpers shared by protocols with similar receive, peek, copy, checksum, zerocopy, drop, and poll behavior. It centralizes common `sk_buff` queue handling for datagram-like and sequenced packet sockets so protocol implementations do not duplicate the same receive and poll logic.

## Important APIs/Data Structures

- `__skb_wait_for_more_packets()` waits on a socket waitqueue until receive-queue state changes, an error occurs, shutdown is observed, connection state becomes invalid, or a signal interrupts the wait.
- `__skb_try_recv_from_queue()`, `__skb_try_recv_datagram()`, `__skb_recv_datagram()`, and `skb_recv_datagram()` implement nonblocking and blocking receive from `struct sk_buff_head` queues with `MSG_PEEK` support.
- `skb_free_datagram()`, `__sk_queue_drop_skb()`, and `skb_kill_datagram()` release or forcibly remove received datagrams.
- `__skb_datagram_iter()`, `skb_copy_datagram_iter()`, `skb_copy_datagram_from_iter()`, and `skb_copy_datagram_from_iter_full()` copy between `sk_buff` linear data, page frags, nested frag lists, and `iov_iter` objects.
- `skb_copy_and_crc32c_datagram_iter()` is compiled under `CONFIG_NET_CRC32C` and copies while updating CRC32C.
- `zerocopy_fill_skb_from_iter()`, `__zerocopy_sg_from_iter()`, and `zerocopy_sg_from_iter()` build scatter-gather skb fragments from user pages; `zerocopy_fill_skb_from_devmem()` handles device-memory DMA-buf backed sends.
- `skb_copy_and_csum_datagram_msg()` copies to a message iterator while validating or computing transport checksums.
- `datagram_poll_queue()` and `datagram_poll()` provide generic poll readiness for a specific receive queue or the socket receive queue.

## Control Flow

Receive begins with `skb_recv_datagram()` or `__skb_recv_datagram()`, which compute receive timeout from socket flags and repeatedly call `__skb_try_recv_datagram()`. The try path checks pending socket errors, locks the receive queue, calls `__skb_try_recv_from_queue()`, then optionally busy-polls while the queue tail has not changed. If no packet is available, blocking callers enter `__skb_wait_for_more_packets()`.

Peek handling is queue-sensitive. `__skb_try_recv_from_queue()` either unlinks an skb for normal receive or increments the skb user reference for `MSG_PEEK`. If a peeked empty skb is shared, `skb_set_peeked()` clones and relinks it before marking it peeked, avoiding mutation of a shared buffer.

Drop handling separates normal release from forced removal. `skb_free_datagram()` consumes the caller-held skb reference. `skb_kill_datagram()` calls `__sk_queue_drop_skb()` so a still-queued peeked skb can be unlinked before `kfree_skb()` releases it, and increments socket drop accounting.

Copy-to-iterator flow is handled by `__skb_datagram_iter()`. It copies the linear head first, then page frags with temporary local mappings, then nested skb fragment lists recursively. On fault or impossible length state, it reverts iterator progress back to the starting offset before returning `-EFAULT`.

Copy-from-iterator flow mirrors the skb layout: fill linear data, then page frags, then nested fragment skbs. The `_full` variant saves and restores iterator state on failure so callers do not observe partial iterator advancement.

Zerocopy send flow pins or references external memory into skb frags. The normal path uses `iov_iter_get_pages2()`, merges adjacent fragments where possible, updates skb length, data length, and truesize, and respects `MAX_SKB_FRAGS`. The devmem path interprets IOVEC or UBUF addresses as offsets into a DMA-buf binding, looks up `net_iov` regions, takes netmem references, and appends netmem-backed rx fragments. `__zerocopy_sg_from_iter()` charges the resulting truesize to stream socket memory accounting or skb write memory allocation.

Checksum flow uses iterator-specific copy callbacks to accumulate partial checksums while copying. `skb_copy_and_csum_datagram_msg()` either validates the complete skb checksum before a short destination copy or computes/copies payload data and folds the checksum, reverting iterator progress on checksum failure.

Poll flow registers the caller with `sock_poll_wait()`, reports socket errors and error queue state, receive shutdown, hangup, readable data, connection-oriented state, and write readiness through epoll masks.

## Dependencies

The file depends on core skb and socket APIs from `<linux/skbuff.h>` and `<net/sock.h>`, waitqueue and scheduler primitives, `iov_iter` helpers, checksum and CRC32C helpers, busy-poll support, tracepoints, page-fragment helpers, and local `"devmem.h"` support for DMA-buf backed device memory. It uses TCP state constants for connection-oriented socket state checks even though the helpers are generic.

## Integration Points

- Built unconditionally by `sources/linux/net/core/Makefile` as `datagram.o`.
- Exports many helpers with `EXPORT_SYMBOL`, making them available to protocol modules and other networking code.
- Integrates with socket waitqueues and poll/select/epoll through `sk_sleep()`, `sock_poll_wait()`, and epoll masks.
- Integrates with skb memory layout and reference management through queue locks, skb users, fragment descriptors, and skb truesize accounting.
- Integrates with optional checksum tracing and CRC support through `trace_skb_copy_datagram_iovec()` and `CONFIG_NET_CRC32C`.
- Integrates with devmem support through `net_devmem_dmabuf_binding`, `net_iov`, and netmem-backed skb fragments.

## Risks

- Receive and peek correctness depends on queue locking, skb reference counts, and preserving `MSG_PEEK` offset semantics; mistakes can create use-after-free, duplicate delivery, or missed packets.
- Blocking receive ordering follows POSIX error/shutdown/signal expectations noted in the file comments; reordering checks can change userspace-visible behavior.
- Iterator copy helpers must revert iterator progress on faults in the right cases, or callers can retry from the wrong offset.
- Recursive fragment-list copying must maintain correct offset and length accounting across linear data, page frags, and nested skbs.
- Zerocopy paths update skb lengths and truesize before later accounting; failure paths and partial progress need careful caller expectations.
- Devmem zerocopy only supports `ITER_IOVEC` and `ITER_UBUF`; accepting other iterator types would misinterpret addresses as DMA-buf offsets.
- Poll readiness combines data queue state, shutdown, errors, connection state, and write space; small changes can break epoll/select behavior for multiple protocols.

## Test/Build Signals

- Baseline kernel networking builds validate this file because `datagram.o` is always selected by the Makefile.
- Protocol receive tests should cover blocking, nonblocking, `MSG_PEEK`, peek offsets, shutdown, socket errors, signals, and busy-poll paths.
- Copy tests should cover linear-only skbs, page frags, nested frag lists, short destination iterators, discard iterators, and injected user-copy faults.
- Checksum tests should cover valid and invalid skb checksums, short message buffers, `CHECKSUM_COMPLETE`, and iterator rollback on checksum failure.
- Zerocopy tests should cover fragment limits, adjacent-page coalescing, socket memory accounting, custom `msg->sg_from_iter`, and devmem DMA-buf bindings.
- Poll tests should cover readable queues, error queues, receive shutdown, full shutdown, connection-oriented close and `TCP_SYN_SENT`, and write-space transitions.
