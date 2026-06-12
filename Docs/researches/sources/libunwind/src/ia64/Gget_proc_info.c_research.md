# Research: sources/libunwind/src/ia64/Gget_proc_info.c

## Purpose
- This file provides the public IA-64 implementation of `unw_get_proc_info()`, which snapshots the procedure metadata currently associated with a cursor.
- It is a thin bridge from the external API to the backend's lazy proc-info construction path.

## Important APIs/Data Structures
- The only exported API is `unw_get_proc_info(unw_cursor_t *cursor, unw_proc_info_t *pi)`.
- It depends on the cursor's cached `c->pi` structure and on `ia64_make_proc_info()` to guarantee that cache is populated and current for `c->ip`.

## Control Flow
- The function casts the public cursor to `struct cursor`, calls `ia64_make_proc_info()`, and propagates any negative error code.
- On success it copies the backend-owned `c->pi` into the caller's output struct and returns `0`.

## Dependencies
- The file depends on `unwind_i.h` for cursor and proc-info definitions and on the parser/script cache infrastructure behind `ia64_make_proc_info()`.
- It relies on the backend maintaining `c->pi` as a fully formed `unw_proc_info_t` snapshot once proc-info creation succeeds.

## Integration Points
- This API is consumed by debuggers, exception runtime helpers, and other users that need a stable copy of start/end IP, GP, LSDA, handler, and unwind-info references.
- It integrates directly with the proc-info caching path, so callers benefit from whatever script-cache or dynamic-info reuse the backend already established.

## Risks
- The wrapper itself is straightforward, but callers can still receive stale or incomplete data if lower layers mis-handle cache invalidation or unwind-table ownership.
- Any future change to `c->pi` lifetime or ownership rules would affect the safety of this blind structure copy.

## Test/Build Signals
- A successful call returning `0` with a populated `unw_proc_info_t` is the core runtime signal for this file.
- There are no local tests here; correctness tracks the broader proc-info parsing and caching machinery rather than custom logic in this wrapper.
