# Research: sources/gcc/libgfortran/io/file_pos.c

## Purpose
Implements file-positioning statements `BACKSPACE`, `ENDFILE`, `REWIND`, and `FLUSH` for libgfortran units.

## Important APIs and Data Structures
- `formatted_backspace(...)`: finds the previous newline in formatted sequential files.
- `unformatted_backspace(...)`: walks backward across record markers in unformatted sequential files.
- Statement entry points `st_backspace`, `st_endfile`, `st_rewind`, `st_flush`.
- `gfc_unit` state fields such as `endfile`, `flags.position`, `previous_nonadvancing_write`, `last_record`, and buffer state.

## Control Flow
Each statement begins with `library_start`, resolves the unit, and coordinates with async I/O when present. `BACKSPACE` rejects direct and unformatted stream access, flushes the formatting buffer if necessary, completes pending nonadvancing records in write mode, and then uses either newline scanning or record-marker scanning to move backward one record. `ENDFILE` rejects illegal access modes, completes pending records, truncates at the current position, and marks the unit as after EOF; if the unit is unconnected, it may create a default unit first. `REWIND` waits for async work, completes pending records, resets the format buffer, seeks to the beginning, and normalizes endfile state. `FLUSH` waits for async work, flushes the format buffer for formatted units, then flushes the stream.

## Dependencies
- `io.h`, `fbuf.h`, `unix.h`, `async.h`, and `<string.h>`.
- Stream helpers such as `sseek`, `sread`, `sflush`, `stell`, `ssize`, `unit_truncate`, and `finish_last_advance_record`.

## Integration Points
This file ties high-level Fortran file-positioning semantics to low-level stream operations and to the async subsystem. It also depends on record-marker format settings and formatted-buffer behavior from other parts of the I/O runtime.

## Risks
- Backspacing unformatted files depends on correct interpretation of record markers and byte-swapping rules.
- Several operations change both physical stream position and multiple unit-state flags; missing one state update can create later semantic drift.
- Async interaction is delicate because some paths return early after waiting and others relock the async I/O mutex manually.

## Test/Build Signals
Critical signals include formatted vs. unformatted backspace behavior, nonadvancing write completion before repositioning, EOF marker transitions, zero-length-file rewind behavior, and async coordination. Endianness and record-marker-size configurations are especially important for `unformatted_backspace`.
