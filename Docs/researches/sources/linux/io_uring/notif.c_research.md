# Research: sources/linux/io_uring/notif.c

## Purpose
This file implements io_uring zero-copy send notification objects. It allocates notification requests, wires them to networking `ubuf_info`, tracks copied-vs-zero-copy usage, links notifications on shared skbs, and completes notifications through task_work.

## Important APIs/Data Structures
The exported APIs are `io_alloc_notif()` and `io_tx_ubuf_complete()`. Important data comes from `io_notif_data`: `ubuf_info`, linked-list pointers, page accounting, and zero-copy usage reporting flags. The local `io_ubuf_ops` supplies networking callbacks for completion and skb linking.

## Control Flow
`io_alloc_notif()` allocates an internal NOP request, initializes task/context fields, sets up `io_notif_data`, and initializes the `ubuf_info` refcount. Network completion calls `io_tx_ubuf_complete()`, updates usage report bits, decrements refs, forwards completion to a linked head if needed, and queues task_work. Task-work completion unaccounts memory, sets notification result flags, completes each linked notification request, and walks `nd->next`.

## Dependencies
It depends on `io_uring.h`, `notif.h`, `rsrc.h`, kernel networking skb zero-copy APIs, task_work, and memory accounting.

## Integration Points
`net.c` uses notifications for `IORING_OP_SEND_ZC` and `IORING_OP_SENDMSG_ZC`. `notif.h` exposes `io_notif_flush()` and memory accounting helpers. Networking calls `io_ubuf_ops.complete` and `link_skb` as skb lifetimes end or are merged.

## Risks
Notification lifetime is shared between io_uring requests, skb refs, and task_work. Linking only works when providers, contexts, and task contexts match. Page accounting must be undone exactly once. Reporting flags must distinguish copied fallback from actual zero-copy use.

## Test/Build Signals
Signals include notification CQEs with `IORING_CQE_F_NOTIF`, usage report flags, successful zero-copy send cleanup, linked skb notification batching, and absence of memory-account leaks after send completion or failure.
