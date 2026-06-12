# Research: sources/linux/drivers/net/ppp/ppp_synctty.c

## Purpose
This file implements synchronous PPP over frame-oriented TTY devices. It registers the `N_SYNC_PPP` line discipline, passes complete PPP frames between the TTY driver and `ppp_generic.c`, and provides a PPP channel without async byte-stuffing or FCS handling.

## Important APIs/Data Structures
- `struct syncppp` stores tty pointer, flags, MRU, dummy async maps for ioctl compatibility, transmit skb, receive queue, tasklet, refcount/completion, locks, and embedded `struct ppp_channel`.
- `sync_ops` provides `.start_xmit = ppp_sync_send` and `.ioctl = ppp_sync_ioctl`.
- `ppp_sync_ldisc` registers line discipline `N_SYNC_PPP`.
- `PPPSYNC_MAX_RQLEN` is defined as an arbitrary receive queue limit, though the active receive path relies on skb queueing to the tasklet.
- `XMIT_WAKEUP` and `XMIT_FULL` coordinate one outstanding transmit frame and TTY wakeups.

## Control Flow
`ppp_sync_init()` registers the line discipline. `ppp_sync_open()` allocates `syncppp`, initializes locks and queues, sets `chan.hdrlen = 2` for address/control bytes, registers a PPP channel, and stores state in `tty->disc_data`. Close clears `disc_data`, waits for users, kills the tasklet, unregisters the channel, purges queues, and frees state.

Transmit begins when the generic PPP layer calls `ppp_sync_send()`. The driver first drains any pending transmit work, accepts one skb if not full, calls `ppp_sync_txmunge()` to apply protocol-field compression and address/control insertion according to negotiated flags, and pushes the full frame to the tty via `ppp_sync_push()`. TTY write wakeups schedule the tasklet to resume output and call `ppp_output_wakeup()` when ready.

Receive treats each `receive_buf` call as one complete frame. `ppp_sync_input()` allocates an skb, copies the frame, rejects flagged/error/oversized frames, strips address/control if present, validates protocol-field length, queues a good frame, or queues a zero-length skb as an error marker. The tasklet sends good frames to `ppp_input()` and zero-length markers to `ppp_input_error()`.

## Dependencies
- TTY line discipline APIs, frame-oriented synchronous tty drivers, and tty write wakeups.
- Generic PPP channel exports from `ppp_generic.c`.
- PPP headers, PPP ioctls, skb queues, tasklets, spinlocks, refcounts, completions, and unaligned access helpers.

## Integration Points
- pppd attaches this channel to a PPP unit through `/dev/ppp` after obtaining the channel index from `PPPIOCGCHAN`.
- Channel ioctls implement the same PPP flags, MRU, and async-map controls expected by user space, even though synchronous PPP ignores async maps for framing.
- Module alias `MODULE_ALIAS_LDISC(N_SYNC_PPP)` supports line-discipline autoloading.

## Risks
- The line discipline assumes one receive callback equals one whole frame; byte-stream TTY drivers would break framing.
- Lifetime safety uses the same `disc_data_lock`/refcount pattern as async PPP and must survive close racing with receive/wakeup callbacks.
- `ppp_sync_txmunge()` may allocate a replacement skb when address/control headroom is missing; failures must clear transmit-full state.
- Error signaling uses zero-length skbs, so tasklet processing must preserve that convention.

## Test/Build Signals
- Build requires `CONFIG_PPP_SYNC_TTY` and TTY support.
- Runtime signals include successful `N_SYNC_PPP` registration, valid channel indices, and frame exchange through a synchronous HDLC-capable TTY.
- Tests should cover protocol compression, address/control insertion and stripping, MRU overflow, flagged receive errors, flush ioctls, write backpressure, and line-discipline close during queued transmit or receive work.
