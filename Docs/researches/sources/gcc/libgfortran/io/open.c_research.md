# Research: sources/gcc/libgfortran/io/open.c

## Purpose
Implements the runtime side of the Fortran `OPEN` statement. It parses option strings into enums, validates combinations, allocates or reuses units, opens backing streams, initializes unit state, and edits connection modes for already-open units.

## Important APIs/Data Structures
- `st_open(st_parameter_open *opp)`: exported entry point that decodes the `OPEN` clause set and drives unit creation/reconfiguration.
- `new_unit(st_parameter_open *opp, gfc_unit *u, unit_flags *flags)`: creates and initializes a previously unused or cleared `gfc_unit`.
- `already_open(st_parameter_open *opp, gfc_unit *u, unit_flags *flags)`: handles reopening or mode edits for an existing connection.
- `edit_modes(st_parameter_open *opp, gfc_unit *u, unit_flags *flags)`: validates and applies mutable `OPEN` attributes on an existing connection.
- `test_endfile(gfc_unit *u)`: updates `u->endfile` when the stream position is at terminal end.
- `st_option` lookup tables map Fortran strings for `ACCESS`, `ACTION`, `FORM`, `STATUS`, `DECIMAL`, `ENCODING`, `CONVERT`, and related options into runtime enums.

## Control Flow
- `st_open` starts with `library_start`, decodes every present character option with `find_option`, resolves `CONVERT` by combining environment overrides and statement/default settings, and checks a few early conflicts such as `READONLY` vs `ACTION`.
- If `NEWUNIT=` is present, it allocates a negative unit number through `newunit_alloc`; otherwise it validates explicit negative unit numbers by requiring a pre-existing `NEWUNIT`-style unit.
- It then obtains a `gfc_unit` through `find_or_create_unit`. If the unit is not yet connected, it calls `new_unit`; otherwise it delegates to `already_open`.
- `new_unit` fills in unspecified defaults, rejects illegal combinations such as `FORM='UNFORMATTED'` with `DELIM`/`BLANK`/`PAD`/`DECIMAL`/`ENCODING`/`ROUND`/`SIGN`, enforces `RECL` requirements for direct access, synthesizes default filenames like `fort.N`, and rejects duplicate file opens unless standard exceptions apply.
- After `open_external` succeeds, `new_unit` writes the stream, flags, record-length policy, stream position, filename copy, format buffer, and async-unit state into `gfc_unit`.
- `already_open` either edits mutable modes in place when the target file is the same, or closes the current stream and rebuilds the unit by calling `new_unit` again for a different file.
- `edit_modes` is the in-place update path. It rejects immutable changes, applies mutable formatting flags, and optionally repositions the stream to rewind or append.
- `st_open` writes back the allocated `NEWUNIT=` value on success and always exits through `library_end`.

## Dependencies
- `io.h` provides the option enums, `st_parameter_open`, `unit_flags`, `gfc_unit`, and unit-management helpers.
- `fbuf.h` is used to initialize or destroy formatted buffers.
- `unix.h` and the stream layer provide `open_external`, `sseek`, `stell`, `ssize`, `sclose`, and filename comparisons.
- `async.h` is used for `ASYNC='YES'` unit initialization.
- Global runtime settings such as `compile_options`, `options.stdin_unit`, `default_recl`, and `max_offset` shape defaults and limits.

## Integration Points
- Produces the `gfc_unit` state consumed later by `inquire.c`, `read.c`, `list_read.c`, and write/positioning code.
- Interacts with the unit tree and locking APIs from unit-management code through `find_unit`, `find_or_create_unit`, `close_unit`, `unlock_unit`, and `newunit_alloc/free`.
- Uses `CONVERT` policy values that affect unformatted data interpretation elsewhere in the runtime.
- Async initialization hooks connect `OPEN` directly to the asynchronous I/O subsystem.

## Risks
- The file encodes a large standards-and-extensions matrix. Small changes to defaults or conflict checks can easily alter long-standing Fortran behavior.
- `new_unit` mixes validation, stream creation, and object initialization, so cleanup and partial-failure paths are easy places for regressions.
- Reopen semantics for preconnected units, scratch files, negative units, and `NEWUNIT=` are subtle and cross-cut with platform stream behavior.
- Record-length logic depends on compile-time marker sizes and runtime global limits; mistakes there can cause overflow or wrong direct-access bounds.

## Test/Build Signals
- Many behaviors are gated by standard mode and compile options, including GNU extensions such as `ACCESS='APPEND'`.
- Build-time variation appears in `HAVE_UNISTD_H`, `HAVE_UNLINK_OPEN_FILE`, and extended real-kind convert options.
- The large `st_option` tables and many `generate_error` paths are good indicators that parser/validation regression tests are important.
- No build or tests were run here; strong coverage would require `OPEN` matrix tests for status/access/form conflicts, `NEWUNIT`, scratch files, convert policy, append/rewind behavior, and reopening existing units.
