# Research: sources/linux/include/linux/tty_ldisc.h

## Purpose
This header declares the TTY line-discipline interface, including the ldisc semaphore, operation table, registration APIs, and helpers for switching and referencing line disciplines.

## Important APIs/data structures
- `struct ld_semaphore` is the custom reader/writer semaphore used to protect line-discipline transitions.
- `struct tty_ldisc_ops` defines ldisc callbacks for open, close, flush, termios, hangup, write wakeup, read, write, ioctl, poll, receive buffer, lookahead, flow control, modem status, and proc output.
- `struct tty_ldisc` binds an operation table to a TTY and reference count.
- APIs include `tty_ldisc_ref()`, `tty_ldisc_ref_wait()`, `tty_ldisc_deref()`, `tty_ldisc_flush()`, `tty_register_ldisc()`, `tty_unregister_ldisc()`, `tty_set_ldisc()`, `tty_ldisc_receive_buf()`, and hangup/reinit helpers.

## Control flow
TTY open attaches a line discipline, I/O routes through its callbacks, receive buffers are delivered via `receive_buf`, and ldisc switching takes write-side semaphore protection while references protect active users. Registration publishes new ldisc operation tables by discipline number.

## Dependencies
The header includes filesystem, wait queue, atomic, list, lockdep, and seq_file support. Debug lock allocation changes the semaphore fields and nested-lock helpers.

## Integration points
It integrates the TTY core, N_TTY, PPP/SLIP and other line disciplines, receive flip buffers, termios changes, poll/ioctl paths, and proc reporting.

## Risks
Line-discipline switching races with read/write/receive callbacks unless references and `ld_semaphore` are used correctly. Callbacks may run in constrained contexts. Incorrect ldisc registration or unregistering while in use can cause crashes.

## Test/build signals
Signals include ldisc registration/unregistration, switching disciplines under I/O load, receive buffer delivery, ioctl/poll behavior, lockdep-clean semaphore use, and hangup/reinit paths.
