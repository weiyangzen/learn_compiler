# Research: sources/gcc/libgfortran/io/inquire.c

## Purpose
Implements the runtime side of the Fortran `INQUIRE` statement for non-`IOLENGTH` queries. The file translates a connected `gfc_unit` or an unconnected filename into the standard inquiry outputs exposed through `st_parameter_inquire`.

## Important APIs/Data Structures
- `st_inquire(st_parameter_inquire *iqp)`: exported entry point that chooses unit-based or filename-based inquiry and brackets the work with `library_start`/`library_end`.
- `inquire_via_unit(st_parameter_inquire *iqp, gfc_unit *u)`: fills inquiry outputs from an existing unit's state.
- `inquire_via_filename(st_parameter_inquire *iqp)`: handles inquiries for files that are not currently connected to a unit.
- `st_parameter_inquire`: carries all optional outputs and bitflags such as `IOPARM_INQUIRE_HAS_*` and `flags2`.
- `gfc_unit`: source of connection state such as `flags`, `recl`, `strm_pos`, `filename`, async state, and stream handle `s`.

## Control Flow
- `st_inquire` begins by normalizing the library error-return flags with `library_start`.
- If no `FILE=` is present, it calls `find_unit` and routes to `inquire_via_unit`.
- If `FILE=` is present, it first tries `find_file`; connected files still go through `inquire_via_unit`, otherwise `inquire_via_filename` synthesizes answers from filesystem probes.
- `inquire_via_unit` is almost entirely flag-driven. For each requested output, it checks `iqp->common.flags` or `iqp->flags2`, derives a string or numeric result from `u->flags` and stream state, and copies it into the caller buffers.
- Unit inquiry covers access mode, action, formatting mode, record length, stream position, next record, blank/pad/decimal/encoding/sign/round policies, async pending state, file size, share mode, carriage control, convert mode, and derived readability/writability booleans.
- Filename inquiry returns mostly `UNDEFINED` or `UNKNOWN` for connection-specific attributes, but still uses helpers like `file_exists`, `file_size`, `inquire_read`, and `inquire_write`.
- If a unit lock was acquired by `find_unit`/`find_file`, `st_inquire` unlocks it before leaving.

## Dependencies
- `io.h` provides `st_parameter_inquire`, `gfc_unit`, flag enums, and helper prototypes.
- `async.h` is used for async inquiry fields such as `PENDING=` and request `ID=`.
- `unix.h` and stream helpers provide `file_exists`, `file_size`, `stream_ttyname`, `ssize`, `stell`, and platform-specific terminal naming behavior.
- String helpers such as `cf_strcpy`, `fstrcpy`, and `fc_strdup` are part of the runtime support layer.

## Integration Points
- Consumes unit state built by `open.c`, updated by read/write/positioning code, and optionally populated with async state from `async.c`.
- Exposes the ABI expected by frontend-generated I/O calls through `st_inquire`.
- Depends on platform-specific stream metadata for stdin/stdout/stderr naming and file size/position reporting.

## Risks
- The behavior is highly flag-matrix driven; adding new inquiry specifiers requires touching several branches and preserving old ABI bits.
- Results such as `POSITION`, `SIZE`, and terminal names depend on live stream state and platform support, so cross-platform differences are intentional but subtle.
- Some responses are derived from mutable runtime state (`u->flags.position`, async queue state, `strm_pos`) rather than directly from the OS, so stale bookkeeping elsewhere can surface as incorrect inquiry answers.
- The file contains multiple duplicated-looking branches for related specifiers like `ACTION`, `PAD`, and connection capabilities; future edits can easily diverge.

## Test/Build Signals
- Strong compile-time variation exists via `HAVE_TTYNAME_R`, `HAVE_TTYNAME`, `__MINGW32__`, and `HAVE_GFC_REAL_17`.
- Runtime behavior depends on `ASYNC_IO`, standard conformance options, and preconnected unit configuration in `options`.
- No standalone tests or build steps are embedded here; correctness is signaled by the exported `st_inquire` ABI, the inquiry flag definitions in `io.h`, and the internal error paths that guard impossible enum states.
