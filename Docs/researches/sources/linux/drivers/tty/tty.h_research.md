# Research: sources/linux/drivers/tty/tty.h

## Purpose

`tty.h` is the internal header for the Linux TTY core. It declares cross-file helpers used by TTY implementation files, defines logging convenience macros, lock subclass constants, flow-change state, audit stubs or prototypes, and a small number of internal helper APIs not exposed as the main public TTY interface.

The file is a contract surface between TTY core implementation units rather than a standalone runtime component.

## Important APIs/Data Structures

The `tty_msg()` family (`tty_debug`, `tty_notice`, `tty_warn`, `tty_err`, `tty_info_ratelimited`) standardizes log messages around `tty_driver_name(tty)` and `tty_name(tty)`.

The anonymous enum with `TTY_LOCK_NORMAL` and `TTY_LOCK_SLAVE` defines lockdep subclasses for nested TTY locks, especially pty master/slave relationships.

`enum tty_flow_change` defines `TTY_FLOW_NO_CHANGE`, `TTY_THROTTLE_SAFE`, and `TTY_UNTHROTTLE_SAFE`. The inline helpers `__tty_set_flow_change()` and `tty_set_flow_change()` update `tty->flow_change`; the latter issues an `smp_mb()` barrier after the assignment.

The header declares line discipline helpers (`tty_ldisc_lock`, `tty_ldisc_unlock`, setup/release/init/deinit/reinit/hangup), write locking helpers, job-control/ioctl helpers, file lifetime helpers, session/controlling-terminal helpers, and buffer management helpers.

When `CONFIG_AUDIT` is enabled, `tty_audit_add_data()` and `tty_audit_tiocsti()` are declared. Otherwise, inline no-op stubs keep callers buildable without audit support.

`tty_insert_flip_string_and_push_buffer()` is declared as an internal convenience helper for inserting and pushing flip-buffer data under the proper port lock.

## Control Flow

This header does not implement control flow beyond the two inline flow-change setters and audit no-op stubs. Its main role is compile-time coordination: implementation files include it to call functions defined in other TTY core files.

The flow-change helpers are used by code that needs to communicate throttle/unthrottle state transitions safely. `tty_set_flow_change()` includes a memory barrier, making it the stronger publication helper when other code observes the state asynchronously.

Audit behavior is selected at compile time. With audit enabled, calls are linked to `tty_audit.c`; without it, calls compile to empty inline functions.

## Dependencies

The header assumes definitions for `struct tty_struct`, `struct tty_port`, `struct tty_ldisc`, `struct tty_driver`, `struct file`, `struct file_operations`, `struct inode`, `struct pid`, `struct kiocb`, `struct iov_iter`, `struct ktermios`, and kernel primitives such as `bool`, `u8`, `ssize_t`, and `speed_t` are available through including translation units.

It depends on TTY public helpers such as `tty_driver_name()`, `tty_name()`, and lock/mutex helpers used by `tty_is_writelocked()`.

Lock subclass definitions align with implementation files that call lockdep APIs, notably TTY buffer handling and pty code.

## Integration Points

The header connects TTY implementation files such as line discipline, ioctl, job control, buffer, audit, port, and I/O code. `tty_buffer.c`, `tty_baudrate.c`, and `tty_audit.c` include it in this work item.

It integrates optional audit behavior with the rest of TTY core by exposing a stable call site regardless of `CONFIG_AUDIT`.

It also exposes `redirected_tty_write()` and internal file allocation/release helpers used by TTY file operations.

## Risks

Because this is an internal header, changes can have broad build impact across the TTY subsystem. Prototype changes must match implementation definitions exactly and may affect many call sites.

Lock subclass and flow-change definitions encode concurrency expectations. Incorrect values or barrier removal could create lockdep false positives, lock ordering bugs, or stale flow-control observations.

The audit no-op stubs must preserve the same call signature as the real functions; mismatches would either break non-audit builds or hide audit-enabled compile errors.

## Test/Build Signals

The strongest signal is a successful kernel build across TTY configurations, especially with and without `CONFIG_AUDIT` and with pty support that exercises lock subclass behavior.

Static checks should verify that each prototype matches exactly one implementation or intended external definition, and that no translation unit depends on undeclared types before including this header.

Runtime signals come indirectly through TTY open/close, line discipline setup/teardown, flip-buffer operation, job-control ioctls, audit logging, and pty nested locking paths.
