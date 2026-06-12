# Research: sources/llvm-project/libc/src/wchar/wcstol.cpp

## Purpose
Implements `wcstol`, which parses a wide string as long, inside `LIBC_NAMESPACE_DECL` using the LLVM libc entrypoint macro.

## Important APIs/Data Structures
Primary callable(s): `long wcstol(const wchar_t *__restrict str, wchar_t **__restrict str_end, int base)`.

## Control Flow
delegates to internal::strtointeger<long>, propagates result.error to libc_errno, updates str_end from parsed_len, and returns the integer result object as the public value. Error paths update `libc_errno` before returning the public failure value.

## Dependencies
Includes: `src/wchar/wcstol.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/str_to_integer.h`.

## Integration Points
Pairs with `sources/llvm-project/libc/src/wchar/wcstol.h`; the symbol is built as a libc wchar entrypoint and may be referenced by generated public `<wchar.h>` declarations.

## Risks
Main risks are C/POSIX semantic edge cases: NUL handling, truncation return values, restartable conversion state, errno propagation, and overlap or buffer-size assumptions.

## Test/Build Signals
Expected signals are libc wchar unit tests plus successful entrypoint compilation. Boundary tests should cover empty strings, zero sizes, null-state conversions, errno paths, and exact truncation behavior where applicable.
