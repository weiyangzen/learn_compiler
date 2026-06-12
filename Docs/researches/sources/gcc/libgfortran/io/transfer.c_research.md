# Research: sources/gcc/libgfortran/io/transfer.c

## Purpose
`transfer.c` is the top-level execution engine for libgfortran data-transfer statements. It owns the runtime path from `st_read`/`st_write` entry points through statement initialization, scalar and array item transfer, record advancement, and statement finalization. The file covers formatted, list-directed, namelist, stream, direct, and unformatted I/O, plus user-defined derived-type I/O dispatch.

## Important APIs/data structures
- Public entry points: `st_read`, `st_write`, `st_iolength`, `st_read_done`, `st_write_done`, `st_wait_async`.
- Transfer entry points exported to generated code: `transfer_integer`, `transfer_unsigned`, `transfer_real`, `transfer_logical`, `transfer_character`, `transfer_character_wide`, `transfer_complex`, `transfer_array`, `transfer_derived`, plus write aliases.
- Core state carrier: `st_parameter_dt`. This file heavily mutates `dtp->u.p`, especially `current_unit`, `mode`, `transfer`, `advance_status`, `sign_status`, `blank_status`, `item_count`, `async`, and record-tracking fields.
- Unit state dependency: `gfc_unit` fields such as `flags`, `recl`, `bytes_left`, `last_record`, `saved_pos`, `previous_nonadvancing_write`, `child_dtio`, `au`, and `s`.
- Local enums/options: `file_mode` and option tables for `ADVANCE`, `DECIMAL`, `ROUND`, `SIGN`, `BLANK`, `DELIM`, `PAD`, and `ASYNCHRONOUS`.
- Format graph dependency: `fnode` and `format_token` drive the formatted transfer interpreters.

## Control flow
- Statement startup begins in `st_read` or `st_write`, which call `library_start` and then `data_transfer_init`.
- `data_transfer_init` validates recursion, acquires or creates the target unit through `get_unit`, auto-opens unopened external units with default flags, resolves async behavior, validates action/form/access constraints, parses format state, resolves per-statement options, and selects the actual transfer callback:
  - `unformatted_read` / `unformatted_write`
  - `list_formatted_read` / `list_formatted_write`
  - `formatted_transfer`
- `data_transfer_init_worker` performs positioning work that depends on the active unit mode, including mode switches, `POS=` validation for stream I/O, and initial record positioning via `pre_position`.
- Scalar transfers go through `wrap_scalar_transfer`, which either enqueues work on an async unit or directly calls the chosen transfer routine.
- Formatted scalar transfers are interpreted descriptor-by-descriptor in `formatted_transfer_scalar_read` and `formatted_transfer_scalar_write`. These functions walk the parsed format, consume edit descriptors, update cursor bookkeeping, invoke low-level numeric/string readers or writers, and handle reversion, slashes, tabs, colon termination, rounding/sign/blank state updates, and DTIO callbacks.
- Unformatted transfers bypass format interpretation. `unformatted_read` and `unformatted_write` read or write raw storage, then perform endian and format conversion, including special handling for wide characters, complex numbers, and `REAL(16)`/`REAL(17)` conversions.
- Array transfers iterate descriptors in `transfer_array_inner`, coalescing contiguous inner dimensions when possible and repeatedly calling the current transfer callback.
- Record boundaries are managed through `next_record`, `next_record_r`, `next_record_w`, `next_record_r_unf`, and `next_record_w_unf`. These functions synchronize record markers, record counters, `bytes_left`, and `POSITION=` semantics across sequential, direct, and stream modes.
- Final cleanup happens in `finalize_transfer`, then `st_read_done_worker` or `st_write_done_worker`. This phase executes namelist I/O if needed, publishes `SIZE=`, resolves end-of-record/endfile state, flushes or advances records, destroys temporary internal-unit streams and format state, unlocks the unit, and frees temporary `NEWUNIT` allocations for internal files.

## Dependencies
- `io.h` provides the central runtime types, error helpers, compile options, unit structures, and most low-level transfer helpers.
- `fbuf.h` supplies statement-level formatted buffering used during mixed read/write positioning, output staging, and non-advancing record handling.
- `format.h` supplies `parse_format`, `next_format`, `unget_format`, and `fnode` descriptor interpretation.
- `unix.h` supplies stream abstractions such as `sread`, `swrite`, `sseek`, `stell`, `sflush`, `sclose`, and `smarkeor`.
- `async.h` supplies async queueing and completion logic including `enqueue_transfer`, `enqueue_done`, `async_wait`, and `collect_async_errors`.
- The file also depends on helpers implemented elsewhere in the I/O subsystem, such as list-directed readers/writers, namelist routines, numeric conversion routines, and format-specific field readers/writers.

## Integration points
- Compiler-generated Fortran I/O lowering calls the exported `st_*` and `transfer_*` entry points in the exact calling sequence documented at the top of the file.
- `unit.c` supplies unit discovery, creation, locking, internal-unit setup, truncation, and `newunit` bookkeeping through `get_unit`, `unlock_unit`, `new_unit`, and `unit_truncate`.
- `unix.c` backs every external and internal stream operation through the `stream` vtable and memory stream constructors.
- Async execution is optional per unit; the same transfer codepath is reused, but wrapped in queued request objects when `dtp->u.p.async` is set.
- User-defined derived-type I/O integrates through `transfer_derived`, `FMT_DT` handling, `fdtio_ptr`, and `ufdtio_ptr`, with `child_dtio` suppressing recursion checks and altering cleanup behavior.

## Risks
- The file is state-dense. Many correctness properties depend on synchronized updates to `dtp->u.p` and `gfc_unit` fields across initialization, transfer, record advancement, and finalization; partial changes are easy to break.
- Format interpretation is large and branch-heavy. Small changes to descriptor handling can alter standard conformance, especially around reversion, non-advancing I/O, slash/tab positioning, and comma-decimal mode.
- Unformatted conversion logic has architecture-specific cases for byte swapping and `REAL(16)`/`REAL(17)` translation. This is a high-risk area for portability regressions.
- Async behavior is layered on top of synchronous logic. Any transfer routine that assumes immediate execution or stack-owned data can break when queued.
- Internal-unit and child-DTIO cleanup paths intentionally differ from normal external-unit teardown; mistakes there can leak format state or free shared unit state too early.

## Test/build signals
- `transfer128.c` exists as a separate translation unit specifically so quadmath linkage is only pulled in when 128-bit transfer entry points are needed; that indicates build/link sensitivity around this file’s exported symbols.
- The source contains many explicit standard-conformance checks and runtime diagnostics, which suggests regression tests should focus on option conflicts, formatted reversion behavior, stream `POS=`, async wait semantics, internal files, namelist, and DTIO callbacks.
- The presence of `HAVE_GFC_REAL_17`, endian-conversion branches, and `compile_options.warn_std` indicates meaningful build-matrix variation across targets and floating-point configurations.
