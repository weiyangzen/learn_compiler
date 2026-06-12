# Research: sources/llvm-project/libcxx/include/__locale_dir/support/openbsd.h

## Purpose

`support/openbsd.h` implements the locale base API for OpenBSD, accounting for OpenBSD's mix of locale-aware and locale-agnostic C functions.

## Important APIs and Data Structures

- `__locale_guard` is present but intentionally does not switch locale because OpenBSD support differs from other BSD-like targets.
- `__locale_t` aliases `::locale_t`, and `__lconv_t` aliases `std::lconv`.
- Wrappers define locale lifecycle, `strto*`, ctype/collation, wide-character classification/conversion, `strftime`, and formatted output.
- `_LIBCPP_*_MASK` macros expose category masks.

## Control Flow

Where OpenBSD has direct `*_l` functions, wrappers forward to them. Several functions ignore the locale and call global C routines. Formatting helpers call `snprintf`/`asprintf` without locale switching.

## Dependencies

The header depends on OpenBSD C locale, ctype, stdio, stdlib, string, time, and wide-character headers when enabled.

## Integration Points

`locale_base_api.h` selects this file for `__OpenBSD__`, giving locale facets the expected `std::__locale` API despite platform differences.

## Risks

Locale arguments are ignored for numeric conversion and several multibyte operations, so behavior may differ from platforms with full `*_l` support. The no-op guard documents this limitation but makes cross-platform assumptions risky.

## Test and Build Signals

Signals include OpenBSD builds, direct wrapper compile coverage, behavior tests documenting ignored-locale paths, and wide-character conversion tests under available locale support.
