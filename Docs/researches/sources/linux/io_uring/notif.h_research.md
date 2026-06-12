# Research: sources/linux/io_uring/notif.h

## Purpose
This header defines io_uring zero-copy notification data and helper APIs used by networking send paths.

## Important APIs/Data Structures
`io_notif_data` embeds `ubuf_info`, links notifications through `next` and `head`, tracks accounted pages, and stores zero-copy report state. Declared APIs are `io_alloc_notif()` and `io_tx_ubuf_complete()`. Inline helpers include `io_notif_to_data()`, `io_notif_flush()`, and `io_notif_account_mem()`.

## Control Flow
Send-zero-copy prep allocates a notification, optionally accounts memory, and passes the `ubuf_info` into networking. Completion or explicit flush calls `io_tx_ubuf_complete()`, eventually queueing task_work to post the notification CQE.

## Dependencies
It depends on networking headers, sockets, nospec, and `rsrc.h` memory accounting helpers. It assumes the request command area can hold `io_notif_data`.

## Integration Points
`net.c` uses these helpers for zero-copy send setup, cleanup, and memory accounting. `notif.c` implements the declared callbacks and `ubuf_info` operations.

## Risks
`io_notif_flush()` must be called while holding the notification context's `uring_lock`. Memory accounting estimates pages from byte length and must match eventual unaccounting.

## Test/Build Signals
Runtime signals include notification completions, memory-account failures from `io_notif_account_mem()`, zero-copy usage flags, and cleanup-triggered flushes when send requests finish.
