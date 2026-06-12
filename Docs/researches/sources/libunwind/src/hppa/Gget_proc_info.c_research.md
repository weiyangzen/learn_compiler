# Research: sources/libunwind/src/hppa/Gget_proc_info.c

## Purpose
Provides the HPPA implementation of `unw_get_proc_info()`, including a fallback for frames that lack DWARF metadata.

## Important APIs/Data Structures
Exports `unw_get_proc_info(unw_cursor_t *cursor, unw_proc_info_t *pi)` and uses `struct cursor` plus the embedded `dwarf_cursor`.

## Control Flow
It first asks `dwarf_make_proc_info()` to populate `c->dwarf.pi`. If that fails, the function fabricates a minimal one-instruction procedure range `[ip, ip+4)` so callers can still treat the current frame as a valid endpoint. On success it copies the parsed `unw_proc_info_t`.

## Dependencies
Depends on `unwind_i.h` and the DWARF backend.

## Integration Points
This is part of the public HPPA target API. Its lenient fallback mirrors the backend’s tolerance for missing unwind info in `_start()`-style frames.

## Risks
Fabricated proc-info is pragmatic but approximate. Consumers that assume full unwind metadata may overinterpret the fallback range.

## Test/Build Signals
Useful tests include procedures with full DWARF info and startup/runtime frames without unwind data, ensuring callers still get a sane range.
