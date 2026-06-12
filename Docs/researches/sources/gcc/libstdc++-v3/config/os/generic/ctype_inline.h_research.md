# Research: sources/gcc/libstdc++-v3/config/os/generic/ctype_inline.h

## Purpose
Implements the generic fallback narrow `ctype<char>` classifier by translating synthetic mask bits into libc predicate calls when `_M_table` is null.

## Important APIs/Data Structures
- `is(mask, char)` dispatches to `isspace`, `isprint`, `iscntrl`, `isupper`, `islower`, `isalpha`, `isdigit`, `ispunct`, `isxdigit`, `isalnum`, `isgraph`, and optionally `isblank`.
- `is(range, mask*)`, `scan_is`, and `scan_not` build on that primitive.

## Control Flow
- If `_M_table` exists, operations are direct lookups. Otherwise masks are synthesized procedurally by repeated predicate calls.

## Dependencies
- Depends on standard C predicates and the synthetic mask layout from `ctype_base.h`.

## Integration Points
- This is the runtime core of the generic backend described in the source comments as portable but slow.

## Risks
- Repeated predicate calls are expensive, and composite-mask semantics depend on libc behaving as expected.

## Test/Build Signals
- Validation should cover every category, especially `blank` when C99 ctype support is enabled.
