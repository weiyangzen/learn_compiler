# Research: sources/linux/drivers/tty/n_null.c

## Purpose

`n_null.c` implements the `N_NULL` tty line discipline, a deliberately inert line discipline used by tty failure paths. It provides a valid registered line discipline object whose read and write operations reject I/O with `-EOPNOTSUPP`, allowing the tty core to park or recover a tty without exposing normal terminal behavior.

## Important APIs and Data Structures

- `n_null_read()` is the line discipline read method and always returns `-EOPNOTSUPP`.
- `n_null_write()` is the line discipline write method and always returns `-EOPNOTSUPP`.
- `null_ldisc` is a `struct tty_ldisc_ops` with owner `THIS_MODULE`, number `N_NULL`, name `n_null`, and the two unsupported I/O methods.
- Module init calls `tty_register_ldisc(&null_ldisc)` and treats registration failure as fatal through `BUG_ON()`.
- Module exit unregisters the line discipline with `tty_unregister_ldisc(&null_ldisc)`.

## Control Flow

The module has no per-tty allocation, no open or close callback, no receive handling, and no internal state. Initialization registers the static `null_ldisc`. Once attached by tty core logic, reads and writes immediately fail as unsupported. Unload unregisters the discipline.

## Dependencies

The file only depends on core Linux types, errno values, the tty line discipline API, and module registration support. It does not depend on termios state, wait queues, flip buffers, low-level driver callbacks, or shared `tty.h` helpers.

## Integration Points

- Registers line discipline number `N_NULL` and module alias `MODULE_ALIAS_LDISC(N_NULL)`.
- Intended integration is through tty core fallback or failure handling rather than normal user-selected terminal operation.
- Exposes no ioctls, poll behavior, receive path, buffering, or private `disc_data`.

## Risks

Because init uses `BUG_ON()` on registration failure, duplicate registration or tty core registration failure would deliberately crash rather than degrade gracefully. The lack of open/close callbacks is appropriate for stateless behavior, but any tty core caller must tolerate missing operations. Any unexpected attachment by userspace or a driver yields unsupported read/write behavior and no buffering, which is the intended contract but can look like device failure.

## Test and Build Signals

Build coverage is simple: the file should compile with tty and module support, and the module metadata should expose the `N_NULL` alias. Runtime signals are successful line discipline registration, ability for tty core paths to attach `N_NULL`, and read/write returning `-EOPNOTSUPP`. Unregister on module exit should leave no registered `N_NULL` discipline.
