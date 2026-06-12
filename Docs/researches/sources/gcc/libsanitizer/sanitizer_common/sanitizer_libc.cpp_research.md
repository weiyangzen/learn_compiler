# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_libc.cpp

## Purpose
This file implements the sanitizer runtime's self-contained subset of libc and POSIX-like routines so the runtime can avoid calling functions that it may itself intercept.

## Important APIs/Data Structures
- Memory routines: `__sanitizer_internal_memcpy`, `__sanitizer_internal_memmove`, `__sanitizer_internal_memset`, plus `internal_memchr`, `internal_memrchr`, `internal_memcmp`
- String routines: `internal_strdup`, `internal_strcmp`, `internal_strncmp`, `internal_strchr`, `internal_strstr`, `internal_strlen`, `internal_strlcpy`, `internal_strlcat`, `internal_strncpy`
- Numeric parsing: `internal_atoll`, `internal_simple_strtoll`
- Wide-char helpers: `internal_wcscpy`, `internal_wcsncpy`, `internal_wcslen`, `internal_wcsnlen`
- Utility predicate: `mem_is_zero`

## Control Flow
- All routines are straight-line hand-written loops rather than delegating to libc
- `memmove` selects forward or backward copying based on pointer order
- `memset` has a simple aligned fast path for 16-byte multiples, then falls back to a byte loop
- `internal_simple_strtoll` skips whitespace, parses sign and digits, clamps on overflow, and optionally reports the parse endpoint
- `mem_is_zero` checks prologue, aligned body, and epilogue while OR-accumulating observed bytes

## Dependencies
- `sanitizer_allocator_internal.h` for `InternalAlloc`
- `sanitizer_common.h` and `sanitizer_libc.h`

## Integration Points
This file supports almost every other runtime component: flag parsing, file/path logic, environment scanning, and low-level string formatting all rely on these intercept-safe helpers.

## Risks
- These routines are intentionally small, not full libc substitutes; edge-case behavior may differ from host libc.
- Performance is acceptable for runtime support code but not necessarily for hot general-purpose paths.

## Test/Build Signals
- `SANITIZER_COMMON_NO_REDEFINE_BUILTINS` is a build signal that this file provides the builtin replacements rather than consuming them.
- Many routines are exercised indirectly by higher-level startup paths such as flag parsing and report-path setup.
