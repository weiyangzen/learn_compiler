# Research: sources/linux/drivers/tty/tty_ldisc.c

## Purpose
`tty_ldisc.c` manages TTY line discipline registration, lookup, reference acquisition, switching, hangup handling, setup, teardown, and `/proc` listing support. It is the bridge between generic TTY I/O and pluggable protocol or terminal processing modules such as `N_TTY`.

## Important APIs/data structures
Important APIs include `tty_register_ldisc()`, `tty_unregister_ldisc()`, `tty_ldisc_ref_wait()`, `tty_ldisc_ref()`, `tty_ldisc_deref()`, `tty_ldisc_lock()`, `tty_ldisc_unlock()`, `tty_ldisc_flush()`, `tty_set_ldisc()`, `tty_ldisc_reinit()`, `tty_ldisc_hangup()`, `tty_ldisc_setup()`, `tty_ldisc_release()`, `tty_ldisc_init()`, and `tty_ldisc_deinit()`.

Key structures are `struct tty_ldisc`, `struct tty_ldisc_ops`, the global `tty_ldiscs[NR_LDISCS]` dispatch table, `tty_ldiscs_lock`, per-tty `ldisc_sem`, and state bits including `TTY_LDISC_CHANGING`, `TTY_LDISC_HALTED`, `TTY_LDISC_OPEN`, and `TTY_HUPPED`.

## Control flow
Line disciplines are registered into `tty_ldiscs[]` under a raw spinlock. `tty_ldisc_get()` validates the discipline number, takes a module reference, optionally requests `tty-ldisc-%d`, allocates a `struct tty_ldisc`, and binds it to the TTY.

Fast users such as IRQ or timer paths call `tty_ldisc_ref()` and only proceed if a read lock can be acquired immediately. File operations use `tty_ldisc_ref_wait()` so they wait for ldisc changes to complete. `tty_set_ldisc()` takes a new ldisc reference, serializes with `tty_lock()` and `tty_ldisc_lock()`, rejects no-op or hung-up cases, closes the old discipline, installs and opens the new one, restores the old discipline or falls back to `N_TTY`/`N_NULL` on failure, notifies the driver with `set_ldisc`, and restarts flip-buffer work.

Hangup first gives the current ldisc a chance to flush, wake, and process hangup callbacks, then takes the write side of `ldisc_sem` and either reinitializes the discipline or kills it. Final release locks both ends of a PTY pair in address order and clears all attached ldiscs.

## Dependencies
The file depends on the custom `ldsem` implementation, module loading, TTY buffer helpers, driver callbacks, proc seq-file support, `N_TTY` and `N_NULL` availability, termios locking, wait queues, and TTY core lifetime management.

## Integration points
`tty_io.c` uses ldisc references for read/write/poll/hangup/open/release. `tty_ioctl.c` changes line disciplines through `TIOCSETD`. `tty_port.c` delivers received bytes into the active ldisc. Individual ldisc modules register their `tty_ldisc_ops` here and rely on this file for module refcount safety.

## Risks
The main risk is concurrent switching or teardown while file operations, flip-buffer work, hangup, or driver callbacks are active. `tty_ldisc_ref()` callers must tolerate `NULL`. Error recovery must keep some discipline attached unless the TTY is being destroyed. Module autoload is capability and sysctl gated. PTY pair locking must avoid deadlock while still stopping both ldiscs.

## Test/build signals
Build with line-discipline autoload enabled and disabled. Runtime signals include `TIOCSETD` success and failure, fallback to `N_TTY` or `N_NULL` after open failure, `/proc/tty/ldiscs` listing, hangup reinitialization, PTY pair close, module unload attempts, and read/write operations blocked during discipline changes.
