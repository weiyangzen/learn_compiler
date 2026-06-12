# Research: sources/gcc/libgfortran/io/close.c

## Purpose
Implements the Fortran `CLOSE` statement, including `STATUS=` handling, async wait integration, scratch-file semantics, and delete-on-close behavior.

## Important APIs and Data Structures
- `close_status` enum and `status_opt[]`: decode `STATUS='KEEP'|'DELETE'`.
- `st_close(st_parameter_close *clp)`: exported statement implementation.
- `gfc_unit`: runtime file-unit object retrieved through `find_unit`.

## Control Flow
`st_close` starts the library call context, parses the optional `STATUS` value, and looks up the target unit. If the unit has pending async I/O, it waits for completion before proceeding. Connected units are then closed through `close_share` and `close_unit`; scratch files reject `KEEP`, and ordinary files honor `DELETE` unless the unit is marked readonly. On platforms that cannot unlink open files, the code defers deletion by copying the filename before closing and removing it afterward. Closing an unconnected unit is a legal no-op.

## Dependencies
- `io.h`, `unix.h`, `async.h`, and `<limits.h>`.
- `<string.h>` only when deletion must be delayed.
- Helpers such as `library_start`, `find_option`, `find_unit`, `async_wait`, `close_share`, `close_unit`, `generate_error`, and `generate_warning`.

## Integration Points
This file coordinates statement-level semantics with the unit table, async subsystem, and host filesystem operations. Its readonly and scratch handling reflect higher-level open-state flags populated elsewhere in the I/O runtime.

## Risks
- Close behavior differs depending on whether the host allows unlinking open files.
- Async wait failures short-circuit the close path; callers must observe the resulting error state correctly.
- Scratch-file deletion relies on the filename still being valid when copied or removed.

## Test/Build Signals
Important signals include `STATUS=KEEP/DELETE`, scratch-file restrictions, readonly warnings, unconnected-unit no-op behavior, and pending async work. Cross-platform tests should cover both `HAVE_UNLINK_OPEN_FILE` paths.
