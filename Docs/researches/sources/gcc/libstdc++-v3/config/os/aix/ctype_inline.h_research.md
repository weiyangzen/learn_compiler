# Research: sources/gcc/libstdc++-v3/config/os/aix/ctype_inline.h

## Purpose
Provides the AIX inline `ctype<char>` classifier and scan operations, including direct access to AIX locale mask arrays.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`.
- The fallback path reads `__OBJ_DATA((*__lc_ctype_ptr))->mask` or `__OBJ_DATA(__lc_ctype)->mask` depending on `_THREAD_SAFE`.

## Control Flow
- If `_M_table` exists, classification is table-based. Otherwise it indexes AIX libc locale data directly.
- Scan operations are thin loops over that primitive.

## Dependencies
- Depends on AIX locale globals/macros such as `__lc_ctype`, `__lc_ctype_ptr`, and `__OBJ_DATA`.

## Integration Points
- This is the actual runtime narrow classifier for AIX when `classic_table()` is null.

## Risks
- The fallback uses AIX-specific internals and has separate thread-safe / non-thread-safe branches.

## Test/Build Signals
- Thread-aware classification tests are important because `_THREAD_SAFE` changes the data source.
