# Research: sources/libunwind/src/coredump/_UPT_resume.c

## Purpose
Provides the resume callback required by the accessor table, but intentionally does not support resuming execution from a coredump-backed cursor.

## Important APIs/Data Structures
Exports `_UCD_resume(unw_addr_space_t, unw_cursor_t *, void *)`.

## Control Flow
The function emits a not-implemented diagnostic and returns `-UNW_EINVAL` unconditionally.

## Dependencies
Depends only on `_UCD_lib.h` and `_UCD_internal.h`.

## Integration Points
Bound to `.resume` in `_UCD_accessors` so generic libunwind code can see that resume is unsupported for this address space instead of invoking undefined behavior.

## Risks
The risk is mostly user expectation: any code path that assumes resume works for coredumps will fail at runtime. The explicit stub is safer than a partial implementation.

## Test/Build Signals
Runtime tests should assert that resume attempts fail cleanly and do not mutate coredump state.
