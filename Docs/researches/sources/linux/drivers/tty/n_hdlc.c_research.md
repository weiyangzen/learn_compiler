# Research: sources/linux/drivers/tty/n_hdlc.c

## Purpose

`n_hdlc.c` implements the `N_HDLC` tty line discipline for synchronous, frame-oriented HDLC devices. Unlike byte-stream terminal processing, this line discipline treats each write as one complete transmit frame, treats each receive callback as one complete receive frame, returns whole frames to readers, and performs no character translation or termios-driven processing. Its main role is to preserve frame boundaries while still using the tty file API for read, write, poll, flush, and ioctl operations.

## Important APIs and Data Structures

- `struct n_hdlc_buf` stores one HDLC frame: list linkage, byte count, and flexible frame buffer.
- `struct n_hdlc_buf_list` wraps a list of buffers, a count, and a spinlock. It is used for active rx frames, active tx frames, free rx buffers, and free tx buffers.
- `struct n_hdlc` is the per-tty line discipline state. It contains the four buffer lists, deferred `write_work`, `tty_for_write_work`, and `tbusy`/`woke_up` flags that prevent recursive transmit wakeup processing from corrupting the tx path.
- Constants define frame and pool policy: `MAX_HDLC_FRAME_SIZE` is 65535, `DEFAULT_RX_BUF_COUNT` is 10, `MAX_RX_BUF_COUNT` is 60, `DEFAULT_TX_BUF_COUNT` is 3, and module parameter `maxframe` is clamped from 4096 to 65535 at init.
- The registered `tty_ldisc_ops` is `n_hdlc_ldisc`, with `open`, `close`, `read`, `write`, `ioctl`, `poll`, `receive_buf`, `write_wakeup`, and `flush_buffer`.

## Control Flow

Module init clamps `maxframe` and registers `N_HDLC`; module exit unregisters it. `n_hdlc_tty_open()` rejects an already-associated tty, allocates `struct n_hdlc`, initializes the deferred write work, stores it in `tty->disc_data`, sets large receive room, sets `TTY_NO_WRITE_SPLIT` when available so large writes stay frame-shaped, and flushes pending driver receive data.

Receive flow enters `n_hdlc_tty_receive()`. The tty driver is expected to call the line discipline with one full HDLC frame. The function drops frames larger than `maxframe`, pulls a free rx buffer or allocates another one while below `MAX_RX_BUF_COUNT`, copies the frame, queues it on `rx_buf_list`, wakes readers, and sends async `SIGIO` for input.

Read flow in `n_hdlc_tty_read()` dequeues one rx frame, waiting unless the file is nonblocking, interrupted, hung up, or the peer is closed. It uses the `cookie` and `offset` continuation mechanism when a caller buffer is smaller than the frame. Once the frame has been fully consumed, the buffer is returned to the rx free pool or freed if the pool has grown above the default count.

Write flow in `n_hdlc_tty_write()` obtains a free tx buffer, waiting unless nonblocking or interrupted. The user data is copied into the buffer, queued on `tx_buf_list`, and `n_hdlc_send_frames()` is called. `n_hdlc_send_frames()` serializes itself with `tbusy`, sends queued frames to `tty->ops->write()` one frame at a time, treats negative errors other than rollback as accepted/dropped frames, returns partial or rollback frames to the head of the tx queue, clears write wakeup when no frame remains, and re-runs if a wakeup arrived during the busy section.

`n_hdlc_tty_wakeup()` schedules deferred write work, so low-level driver write availability does not re-enter the tx loop directly. `flush_rx_queue()` and `flush_tx_queue()` move active buffers back to free lists. Close clears `TTY_NO_WRITE_SPLIT`, detaches state, wakes waiters, cancels write work, frees all buffer lists, and releases the line discipline object.

## Dependencies

The file depends on the tty line discipline API, tty wait queues, tty driver write callbacks, poll bits, fasync signaling, list and spinlock primitives, workqueues, user-copy helpers for ioctl return values, and shared tty helpers from `tty.h`, especially `n_tty_ioctl_helper()` for default tty ioctls.

## Integration Points

- TTY line discipline registration under `N_HDLC`, alias `MODULE_ALIAS_LDISC(N_HDLC)`.
- Low-level synchronous HDLC tty drivers must pass complete frames to `receive_buf` and should accept either whole transmit frames or reject them as busy.
- User-space programs interact through standard tty `read`, `write`, `poll`, `FIONREAD`, `TIOCOUTQ`, and `TCFLSH` operations.
- `write_wakeup` integrates with low-level driver readiness and schedules frame transmission work.

## Risks

The implementation assumes receive callbacks already represent whole frames; a driver that fragments or coalesces frames breaks user-visible semantics. Transmit depends on the low-level driver's `write()` returning the full frame length, partial count, rollback `-ERESTARTSYS`, or error consistently. Frames larger than `maxframe` are silently truncated on write and dropped on receive, so userspace must know the module parameter. Dynamic rx buffer growth is bounded by active queued count, but high receive rates can still drop frames when no rx buffer is available. The tx path's `tbusy`/`woke_up` state and workqueue cancellation are critical for avoiding reentrancy and use-after-free during close.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_N_HDLC` and successful registration log output showing the clamped `maxframe`. Runtime tests should switch a tty to `N_HDLC`, verify a write is delivered to the driver as one unsplit frame, verify each receive callback becomes exactly one read frame, exercise short user reads with continuation, check `FIONREAD` reports only the next frame size, check `TIOCOUTQ` includes driver and queued frame bytes, test nonblocking read/write empty cases, trigger `TCFLSH`, and close while write work is pending. Error tests should include receive frames above `maxframe`, tx driver partial writes, rollback `-ERESTARTSYS`, peer hangup, and buffer exhaustion.
