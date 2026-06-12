# Research: sources/linux/tools/include/nolibc/stddef.h

## Purpose

`stddef.h` supplies nolibc's minimal standard definition helpers.

## Important APIs and Data Structures

Important macros are `NULL` and `offsetof(TYPE, FIELD)`. The header includes `stdint.h`, which provides `size_t`, `ptrdiff_t`, and pointer-sized integer types.

## Control Flow

There is no runtime flow. `offsetof()` expands to `__builtin_offsetof()`.

## Dependencies

The file includes `nolibc.h` and `stdint.h`, and depends on compiler support for `__builtin_offsetof`.

## Integration Points

`types.h` uses `offsetof()` for `container_of()`, and many headers rely on `NULL` and size-related typedefs through the nolibc umbrella.

## Risks

Recursive inclusion through `nolibc.h` is guarded but makes include ordering important. The header is intentionally minimal compared with a full standard `<stddef.h>`.

## Test and Build Signals

Signals include direct inclusion tests, `container_of()` compile checks, and structure offset checks in syscall-facing types.
