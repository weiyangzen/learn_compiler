# Research: sources/linux/drivers/net/ppp/ppp_async.c

## Purpose
This file implements asynchronous PPP over TTY serial lines. It registers the `N_PPP` line discipline, frames PPP packets with async HDLC byte-stuffing and FCS, exposes a `ppp_channel` to `ppp_generic.c`, and decodes incoming byte streams into PPP frames.

## Important APIs/Data Structures
- `struct asyncppp` stores tty state, negotiated flags, MRU, async control maps, transmit and receive locks, current transmit/receive skbs, output buffer pointers, receive queue, tasklet, refcount, completion, and embedded `struct ppp_channel`.
- `async_ops` provides `.start_xmit = ppp_async_send` and `.ioctl = ppp_async_ioctl` to the generic PPP layer.
- `ppp_ldisc` registers line discipline `N_PPP` with open, close, hangup, ioctl, receive, and write-wakeup callbacks.
- `xaccm` and `raccm` implement async character escaping and receive filtering.
- State bits `SC_TOSS`, `SC_ESCAPE`, and `SC_PREV_ERROR` track receive-frame errors and escapes.

## Control Flow
`ppp_async_init()` registers the line discipline. `ppp_asynctty_open()` allocates and initializes `asyncppp`, sets default ACCM values and MRU, registers a PPP channel, and stores it in `tty->disc_data`. Close clears `disc_data`, waits for outstanding references, kills the tasklet, unregisters the channel, and frees queued skbs.

Transmit starts when `ppp_generic.c` calls `ppp_async_send()`. The driver accepts at most one active skb, calls `ppp_async_encode()` to add flags, optional address/control fields, optional protocol compression, escaped payload bytes, and FCS, then `ppp_async_push()` writes buffered bytes to the tty. TTY write wakeups schedule the tasklet, which continues pushing and calls `ppp_output_wakeup()` when the generic layer can provide more data.

Receive starts in `ppp_asynctty_receive()`, which locks receive state and passes raw bytes to `ppp_async_input()`. Input scans ordinary bytes in bulk, handles escapes, flags, control-character filtering, FCS validation, address/control stripping, protocol field validation, LCP option peeking, and enqueues completed skbs. The tasklet drains the receive queue to `ppp_input()` and reports prior-frame errors through `ppp_input_error()`.

## Dependencies
- TTY line discipline APIs and tty write/wakeup operations.
- Generic PPP channel APIs exported by `ppp_generic.c`.
- PPP definitions, PPP ioctls, CRC-CCITT FCS helpers, unaligned access helpers, tasklets, skb queues, refcounts, and completions.
- `CONFIG_PPP_ASYNC` selects `CRC_CCITT` in Kconfig.

## Integration Points
- User space uses tty ioctls such as `PPPIOCGCHAN` and `PPPIOCGUNIT` to attach a TTY PPP channel to a `/dev/ppp` unit.
- Channel ioctls expose PPP flags, ACCM maps, and MRU to pppd.
- `async_lcp_peek()` observes LCP Configure-Request and Configure-Ack packets to update MRU and ACCM promptly.
- Module alias `MODULE_ALIAS_LDISC(N_PPP)` allows line-discipline based autoloading.

## Risks
- Lifetime safety relies on `disc_data_lock`, refcounts, and close waiting; receive and wakeup callbacks can race with line-discipline close.
- The transmit path handles recursive tty write wakeups with `XMIT_BUSY`; regressions can deadlock or drop wakeups.
- Receive overflow, bad FCS, escape-at-frame-end, and tty error flags must preserve proper `ppp_input_error()` signaling.
- LCP frames must bypass negotiated compression/escaping options; otherwise negotiation packets can become unreadable to peers.

## Test/Build Signals
- Build requires PPP async support and TTY support.
- Runtime signals include successful `N_PPP` ldisc registration, `PPPIOCGCHAN` returning a valid channel index, and bidirectional frames through a pppd-controlled async tty.
- Focused tests should cover ACCM changes, MRU limits, FCS failure, tty write backpressure, flush ioctls, LCP option peeking, and ldisc close while receive/wakeup work is active.
