# Research: sources/linux/net/strparser/strparser.c

## Purpose

`strparser.c` implements a generic stream parser that assembles framed messages from an skb byte stream. It supports socket callback mode, where it reads from a lower socket via `read_sock`, and direct mode, where callers feed skbs to `strp_process()`.

## Important APIs and Data Structures

- `strp_init()`, `strp_stop()`, `strp_done()`, `strp_unpause()`, `strp_check_rcv()`, `strp_data_ready()`, and `strp_process()` are the exported API.
- `struct strparser` state includes `skb_head`, `skb_nextp`, `need_bytes`, paused/stopped flags, callbacks, work items, timer work, and statistics.
- `_strp_msg()` accesses stream parser metadata stored in `sk_buff->cb` through `struct sk_skb_cb`.
- `strp_wq` is a single-thread workqueue used for deferred receive processing and timeout handling.
- Callback hooks include `parse_msg`, `rcv_msg`, optional `read_sock`, `read_sock_done`, `abort_parser`, `lock`, and `unlock`.

## Control Flow

`strp_init()` validates callbacks, chooses socket-lock defaults when a lower socket exists, initializes work items, and clears parser state. In socket mode, upper layers call `strp_data_ready()` from lower socket data-ready handling. If the socket lock is available and enough bytes are present, it calls `strp_read_sock()` directly; otherwise it queues work.

The parser core is `__strp_recv()`. It clones incoming skbs, appends data to an in-progress message through `frag_list` or `next`, calls `parse_msg()` until the full message length is known, enforces maximum message size, tracks bytes needed, starts a message timeout, and delivers completed messages through `rcv_msg()`. Extra bytes remain for subsequent parsing.

Timeout work calls `abort_parser(-ETIMEDOUT)`. Parser errors free the current skb and delegate to `abort_parser()`. `strp_done()` cancels work and frees any partially assembled skb after the parser has already been stopped.

## Dependencies

The file depends on skbuff cloning/uncloning, socket `read_sock` or caller-fed skbs, workqueues, delayed work timers, lower socket locking, skb control-buffer layout, and callback contracts from `<net/strparser.h>`.

## Integration Points

Upper-layer stream protocols use this helper to turn TCP-like byte streams into complete protocol messages. They provide parse and receive callbacks and can pause/unpause delivery for backpressure. Socket mode integrates with lower socket data-ready callbacks; direct mode integrates with any code that can feed skb ranges.

## Risks

The parser is sensitive to skb ownership and layout. Cloning, pulling nonzero offsets, appending frag lists, and preserving the head skb metadata must be correct to avoid leaks or corrupt message assembly. `parse_msg()` return conventions are critical: zero means need more header, positive is full length, and negative aborts or interrupts parsing. Workqueue locking must synchronize BH socket callbacks and process-context reads. Timeout cancellation must match message completion and teardown.

## Test and Build Signals

Build signals include `CONFIG_STREAM_PARSER` and successful `BUILD_BUG_ON` for skb control-buffer size. Runtime tests should cover fragmented headers, fragmented payloads, multiple messages in one skb, overlarge frames, parser errors, pause/unpause, timeout aborts, direct `strp_process()` mode, socket-owned lock contention, memory allocation failures, and clean `strp_stop()` plus `strp_done()` teardown.
