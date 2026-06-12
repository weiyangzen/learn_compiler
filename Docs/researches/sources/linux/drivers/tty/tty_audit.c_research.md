# Research: sources/linux/drivers/tty/tty_audit.c

## Purpose

`tty_audit.c` creates audit records from TTY input. It buffers per-signal-struct TTY data for the current task, emits `AUDIT_TTY` records with task identity and device metadata, logs `TIOCSTI` injections separately, and flushes/frees audit buffers on task exit.

The implementation avoids logging when audit TTY capture is disabled, when data comes from a PTY master, and by default when canonical no-echo input suggests password entry unless password logging is explicitly enabled.

## Important APIs/Data Structures

`struct tty_audit_buf` is the core buffer. It has a mutex, source `dev_t`, canonical-mode flag, valid byte count, and a separately allocated `data` buffer of `TTY_AUDIT_BUF_SIZE` bytes.

`tty_audit_buf_ref()` reads `current->signal->tty_audit_buf`. `tty_audit_buf_get()` lazily allocates and installs a buffer with `cmpxchg()`, so threads sharing a signal struct race safely to create one buffer.

`tty_audit_log()` formats an `AUDIT_TTY` record with description, pid, uid, audit login uid, session id, major/minor, command name, and hex-encoded data.

Public functions are `tty_audit_add_data()`, `tty_audit_tiocsti()`, `tty_audit_push()`, `tty_audit_exit()`, and `tty_audit_fork()`.

`TTY_AUDIT_BUF_SIZE` is 4096, and buffered data is flushed when the device/mode changes, when the buffer fills, when explicitly pushed, or when the task exits.

## Control Flow

On fork, `tty_audit_fork()` copies the audit TTY flags from the current signal struct into the new one. It does not copy buffered data.

When TTY input arrives, callers invoke `tty_audit_add_data(tty, data, size)`. The function reads `current->signal->audit_tty`, returns if auditing is disabled, ignores zero-size input, skips PTY masters, applies password/no-echo filtering, obtains the per-signal audit buffer, and appends data under the buffer mutex.

If the incoming data's `dev_t` or canonical-mode state differs from the buffered state, `tty_audit_add_data()` first calls `tty_audit_buf_push()` to emit the previous chunk. It then copies data in runs that fit the 4096-byte buffer and flushes whenever the buffer becomes full.

`tty_audit_push()` explicitly flushes the current buffer if TTY auditing is enabled. It returns `-EPERM` when audit TTY capture is disabled for the current signal struct.

`tty_audit_tiocsti()` computes the TTY device number, tries to push pending audit data, and logs a one-byte `ioctl=TIOCSTI` record if audit is enabled.

On task exit, `tty_audit_exit()` exchanges `current->signal->tty_audit_buf` with `ERR_PTR(-ESRCH)`, flushes pending data, and frees the buffer. The sentinel prevents later users from treating the exited signal state as allocatable.

## Dependencies

The file depends on the kernel audit subsystem (`audit_log_start`, `audit_context`, `audit_log_format`, `audit_log_untrustedstring`, `audit_log_n_hex`, `audit_log_end`, `audit_get_loginuid`, `audit_get_sessionid`, `audit_enabled`, `audit_log_lost`), memory allocation, task identity helpers, and TTY/termios predicates.

It includes the internal `tty.h` header for prototypes and audit integration with the rest of the TTY core.

Filtering depends on TTY metadata: driver major/minor, minor start, index, type/subtype, canonical mode via `L_ICANON(tty)`, and echo mode via `L_ECHO(tty)`.

## Integration Points

The primary integration is from TTY receive paths that call `tty_audit_add_data()` when user input is processed. `tty_audit_tiocsti()` integrates with ioctl handling for injected input.

Process lifecycle code calls `tty_audit_fork()` and `tty_audit_exit()` to maintain per-signal audit state.

Configuration flags in `current->signal->audit_tty` control enablement and password logging through `AUDIT_TTY_ENABLE` and `AUDIT_TTY_LOG_PASSWD`.

The file is conditionally exposed by `tty.h`: audit-enabled builds link these real functions, while non-audit builds use no-op stubs.

## Risks

The buffer is shared by threads in the same signal struct, so mutex coverage is essential. Missing locks could interleave data from different TTYs or corrupt `valid`.

Filtering is security-sensitive. Over-logging can capture passwords or sensitive input; under-logging can lose audit evidence. The canonical/no-echo heuristic is important but not a complete semantic understanding of every application.

`tty_audit_exit()` assumes the process is single-threaded at that lifecycle point. Calling it under different conditions would risk concurrent access to a freed buffer.

Allocation failure drops audit data after logging an audit-lost message. Systems that require complete audit trails need to treat this as a significant signal.

Device attribution uses driver major/minor start plus TTY index. Incorrect driver metadata at the call site would produce misleading audit records.

## Test/Build Signals

Build signals include successful `CONFIG_AUDIT=y` compilation and non-audit compilation through the stubs in `tty.h`.

Runtime tests should enable TTY auditing, type data on a real TTY or PTY slave, verify `AUDIT_TTY` records contain expected pid/uid/session/device and hex data, confirm PTY master data is skipped, and verify canonical no-echo input is suppressed unless `AUDIT_TTY_LOG_PASSWD` is set.

Lifecycle tests should confirm explicit `tty_audit_push()` flushes pending bytes, full 4096-byte buffers flush automatically, switching TTY devices or canonical state flushes the previous buffer, `TIOCSTI` emits a separate ioctl record, and process exit flushes and frees buffered data without warnings.
