# Research: sources/llvm-project/libcxx/include/__locale_dir/support/llvm_libc.h

## Purpose

`support/llvm_libc.h` implements the locale base API for LLVM libc configurations, providing minimal locale lifecycle wrappers and importing no-locale support for unsupported locale-sensitive operations.

## Important APIs and Data Structures

- `__locale_t` aliases `::locale_t`.
- `_LIBCPP_*_MASK` macros map to C locale category masks.
- Library-build wrappers provide `__newlocale`, `__freelocale`, `__setlocale`, and `__localeconv`.
- The file includes no-locale character, conversion, formatting, and strtonum helpers.

## Control Flow

Direct wrappers forward to LLVM libc locale lifecycle functions. Operations beyond that are supplied by no-locale headers, so their `__locale_t` arguments are ignored.

## Dependencies

The file depends on C locale, stdio, cstdlib, ctype headers, and no-locale support headers.

## Integration Points

`locale_base_api.h` selects this file when `_LIBCPP_LIBC_LLVM_LIBC` is true, giving libc++ facets a complete but locale-light wrapper set.

## Risks

The no-locale helpers intentionally do not honor per-locale behavior, so localized behavior may be limited. Missing category masks or lifecycle functions in LLVM libc would break the selection.

## Test and Build Signals

Signals include LLVM libc target builds, no-locale numeric/time/money behavior tests, locale lifecycle compile/link tests, and wide-character gated conversion tests.
