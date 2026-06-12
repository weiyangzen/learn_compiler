# Research: sources/gcc/libgfortran/io/intrinsics.c

## Purpose
Implements legacy and GNU Fortran I/O-related intrinsics that operate on runtime units: character-at-a-time input/output, flushing, seeking/telling, tty checks, and terminal name lookup.

## Important APIs/Data Structures
- `PREFIX(fgetc)`, `PREFIX(fget)`: read one character from a unit or the default input unit.
- `PREFIX(fputc)`, `PREFIX(fput)`: write one character to a unit or the default output unit.
- `flush_i4`, `flush_i8`: `FLUSH` intrinsic entry points for 4-byte and 8-byte integer units.
- `fseek_sub`, `PREFIX(ftell)`, `ftell_i*_sub`: positioning and offset-reporting intrinsics.
- `isatty_l4`, `isatty_l8`, `ttynam_sub`, `ttynam`: terminal capability/name queries.
- `gfc_unit`: accessed via `find_unit`; its `mode`, `s`, and buffering state govern all operations.

## Control Flow
- Each intrinsic resolves a runtime unit through `find_unit`; failure usually returns `-1`, zero, or blank output rather than raising a hard runtime error.
- `fgetc` resets the format buffer, flushes if the unit was previously writing, switches mode to reading, pre-fills the Fortran character result with spaces, reads one byte with `sread`, and unlocks the unit.
- `fputc` mirrors that behavior for writes: reset buffer, flush if coming from read mode, switch to writing, `swrite` one byte, unlock, return status.
- Macro expansions (`FGETC_SUB`, `FGET_SUB`, `FPUTC_SUB`, `FPUT_SUB`, `FTELL_SUB`) generate the typed wrapper ABI variants expected by the frontend for different integer kinds.
- `flush_i4`/`flush_i8` either flush all units or a specific unit stream.
- `fseek_sub` calls `sseek` on the stream and returns success/failure through an optional status argument.
- `gf_ftell` first flushes pending formatted-buffer state with `fbuf_reset`, compensates stream position if needed, then calls `stell`.
- `isatty_*` and `ttynam*` are thin wrappers over `stream_isatty` and `stream_ttyname`.

## Dependencies
- `io.h` provides unit lookup, mode enums, and exported prototypes.
- `fbuf.h` supplies `fbuf_reset` so character-level intrinsics stay coherent with formatted buffering.
- `unix.h` supplies stream operations such as `sread`, `swrite`, `sseek`, `stell`, `stream_isatty`, and `stream_ttyname`.
- Global options define the default stdin/stdout units through `five` and `six` conventions.

## Integration Points
- These intrinsics sit beside statement-driven I/O and share the same `gfc_unit` table, locking model, and stream layer.
- Mode transitions here must stay consistent with formatted/unformatted read and write code, since the same unit may be reused immediately by statement I/O.
- The typed wrapper macros expose the ABI surface consumed by frontend-generated intrinsic calls.

## Risks
- The character intrinsics operate below higher-level record semantics; callers can observe surprising results if they interleave them with formatted record I/O on the same unit.
- `gf_ftell` depends on `fbuf_reset` and a corrective `sseek`, so buffer bookkeeping regressions elsewhere can corrupt offsets.
- Failure handling is intentionally minimal and mostly status-code based, which makes silent misuse easier than statement I/O.
- Behavior around default units assumes the traditional Fortran unit mapping and stream support from the platform layer.

## Test/Build Signals
- Macro-generated entry points for integer kinds 1/2/4/8 are a clear ABI signal.
- Build behavior depends on the stream layer in `unix.h` and buffering support in `fbuf.h`.
- No local tests were run here; validation pressure would normally come from libgfortran intrinsic tests covering mixed unit modes, `FLUSH`, `FSEEK/FTELL`, and tty-dependent intrinsics.
