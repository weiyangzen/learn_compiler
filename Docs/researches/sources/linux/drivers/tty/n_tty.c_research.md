# Research: sources/linux/drivers/tty/n_tty.c

## Purpose

`n_tty.c` implements Linux's standard `N_TTY` line discipline. It provides POSIX terminal input processing, canonical and non-canonical reads, echo handling, output post-processing, software flow control, signal generation, job-control checks, packet-mode notifications for ptys, tty read/write/poll/ioctl behavior, and a reusable inheritance helper for line disciplines that subclass N_TTY behavior.

## Important APIs and Data Structures

- `struct n_tty_data` is the per-tty state. It contains producer-published read indices (`read_head`, `commit_head`, `canon_head`), echo indices, a 256-bit special-character map, overrun rate-limit state, canonical/raw mode flags, read and echo circular buffers, read delimiter bitmap, consumer-published `read_tail` and `line_start`, lookahead count, output column state, and `atomic_read_lock`/`output_lock`.
- `N_TTY_BUF_SIZE` is 4096 and all read/echo buffer indexing uses `MASK()`. Canonical lines can occupy the full buffer including delimiter; non-canonical input reserves space so a later canonical transition can insert line state.
- Echo operation bytes use `ECHO_OP_START`, `ECHO_OP_MOVE_BACK_COL`, `ECHO_OP_SET_CANON_COL`, and `ECHO_OP_ERASE_TAB` to defer terminal column mutations until output space is actually available.
- Registered operations are held in `n_tty_ops`: `open`, `close`, `flush_buffer`, `read`, `write`, `ioctl`, `set_termios`, `poll`, `receive_buf`, `write_wakeup`, `receive_buf2`, and `lookahead_buf`.
- Exported API `n_tty_inherit_ops()` copies `n_tty_ops` into another line discipline and clears owner. `n_tty_init()` registers `N_TTY`.

## Control Flow

`n_tty_open()` allocates `struct n_tty_data`, initializes locks and overrun state, stores it in `tty->disc_data`, clears halted state, derives processing mode through `n_tty_set_termios()`, and unthrottles the tty. `n_tty_close()` emits pty packet flush notification when needed, takes the termios write lock, frees state, and clears `disc_data`.

Input arrives through `n_tty_receive_buf()` or `n_tty_receive_buf2()`, both using `n_tty_receive_buf_common()`. That function takes the termios read lock, computes available room from producer and consumer indices, applies `PARMRK` expansion accounting, handles canonical overflow rules, and calls `__receive_buf()` for accepted chunks. It updates `tty->receive_room`, throttles or unthrottles low-level input, and restarts flip-buffer work if the producer previously ran out of room.

`__receive_buf()` selects the processing path. `real_raw` copies bytes directly into the ring. `raw` and suitable `EXTPROC` modes store bytes with only flagged-character handling. Closing mode only handles flow-control-related input. Standard mode strips or lowercases input as configured, processes flagged break/parity/frame/overrun bytes, handles literal-next, maps special characters using `char_map`, and otherwise calls `n_tty_receive_char()`.

Special input handling includes software flow control (`START_CHAR`, `STOP_CHAR`, `IXANY`), signal characters (`INTR`, `QUIT`, `SUSP`) through `isig()`, CR/LF translation, canonical erase/word-erase/kill/reprint/literal-next/newline/EOF/EOL processing, `PARMRK` doubling of 0xff, and echo generation. Canonical line completion sets a bit in `read_flags`, stores the delimiter, publishes `canon_head`, wakes readers, and sends async input notification. Noncanonical/raw paths publish `commit_head`.

Read flow in `n_tty_read()` first performs job-control checks, serializes readers with `atomic_read_lock`, takes the termios read lock, computes VMIN/VTIME behavior, and waits on `read_wait` until input is available, hangup occurs, nonblocking mode returns, a signal interrupts, or timeout expires. Canonical reads use `canon_copy_from_read_buf()` to copy one logical line and handle EOF-as-zero-length-read semantics. Noncanonical reads use `copy_from_read_buf()` from `commit_head`. Continuation reads keep the locks via the `cookie` mechanism until the caller drains available data or `n_tty_continue_cookie()` releases them.

Write flow in `n_tty_write()` performs `TOSTOP` job-control checks, takes the termios read lock, flushes pending echoes, then either applies output post-processing (`OPOST`) with `process_output_block()`/`process_output()` or writes raw blocks under `output_lock`. It waits on `write_wait` if the low-level driver has no space and sets `TTY_DO_WRITE_WAKEUP` for async notification when data remains.

Termios changes through `n_tty_set_termios()` rebuild canonical delimiter state, publish existing buffered data appropriately, recompute `icanon`, `raw`, and `real_raw`, rebuild the special-character bitmap, and restarts a tty stopped by `IXON` when `IXON` is cleared. Poll and ioctl query input availability, packet status, hangup, output readiness, queued output (`TIOCOUTQ`), and queued input (`TIOCINQ`).

## Dependencies

This file depends on the tty core, termios flag macros, tty flip-buffer work, tty wait queues, pty link packet mode, tty audit hooks, fasync signaling, scheduler waits, signal/job-control helpers, bitmaps, memory barriers, mutexes, rwsems, vmalloc, user-copy helpers, and shared tty internals from `tty.h`.

## Integration Points

- Registered as the default `N_TTY` line discipline and used as the fallback terminal discipline.
- Consumes low-level driver receive buffers via `receive_buf`/`receive_buf2` and reports `receive_room` plus throttle/unthrottle state back to drivers.
- Calls low-level tty driver `write`, `put_char`, `flush_chars`, `flush_buffer`, `write_room`, and buffer work functions.
- Integrates with pty packet mode through `TIOCPKT_*` status bytes and linked tty wakeups.
- Integrates with process/session control by sending terminal-generated signals and enforcing foreground process group checks.
- Provides `n_tty_inherit_ops()` for other line disciplines that want N_TTY defaults with selected overrides.

## Risks

The code is concurrency-sensitive. Producer and consumer indices rely on explicit acquire/release memory ordering, `termios_rwsem`, `atomic_read_lock`, and `output_lock`; changing these paths can cause stale data, overwritten unread input, lost wakeups, or echo/column mismatches. Canonical EOF, overflow, and mode-switch behavior is subtle and user-visible. Echo buffering must preserve multi-byte echo operations atomically under low output space. Signal processing temporarily upgrades locking by dropping and reacquiring the termios semaphore, which is easy to break. Flow control and throttle paths interact with pty and hardware drivers differently. `real_raw` is only valid when driver and termios flags make flagged-error handling unnecessary.

## Test and Build Signals

Build signals include successful registration of `N_TTY` during tty initialization and successful export of `n_tty_inherit_ops()`. Runtime tests should cover canonical line reads, EOF zero-length reads, erase/word erase/kill/reprint/literal-next, UTF-8 continuation erase behavior with `IUTF8`, noncanonical VMIN/VTIME combinations, raw and real-raw paths, `PARMRK`, break/parity/frame/overrun handling, CR/LF input and output translations, echo modes including `ECHOCTL`, `ECHOPRT`, and `ECHOKE`, software flow control with `IXON`/`IXANY`, `ISIG` signal generation with and without `NOFLSH`, `TOSTOP` job control, pty packet mode, poll readiness, `TIOCINQ`, `TIOCOUTQ`, hangup and peer close behavior, and termios transitions while buffered input exists.
