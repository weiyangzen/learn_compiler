# Research: sources/llvm-project/libcxx/include/__locale_dir/locale_base_api.h

## Purpose

`locale_base_api.h` defines the common internal contract that hides platform-specific locale APIs behind `std::__locale` wrappers and category masks.

## Important APIs and Data Structures

- The documented contract includes `__locale_t`, `__lconv_t`, locale lifecycle functions, strtod-family functions, classification/collation functions, multibyte conversion functions, and formatted output helpers.
- Platform branches include Apple, FreeBSD, NetBSD, OpenBSD, Windows, Fuchsia, LLVM libc, Linux, Newlib, and AIX support headers.
- The compatibility fallback defines `_LIBCPP_*_MASK` macros and inline wrappers around `newlocale`, `*_l`, and fallback `__libcpp_*_l` helpers.

## Control Flow

If localization is enabled, preprocessor branches select exactly one platform support implementation. The generic fallback includes IBM and BSD fallback helpers, then defines wrapper functions in `std::__locale`.

## Dependencies

The header depends on `__config`, platform C locale headers, and support headers under `__locale_dir/support` or `__locale_dir/locale_base_api`.

## Integration Points

All libc++ locale facets and conversion helpers depend on this normalized API so they can call `__locale::__strtod`, `__locale::__snprintf`, `__locale::__mbsrtowcs`, and similar names uniformly.

## Risks

The file is a cross-platform dispatch point: wrong platform selection or missing wrappers break large parts of localization. Several functions are needed by headers, so they must remain inline or exported as documented. Category masks must match the target C library.

## Test and Build Signals

Signals include localized libc++ builds across supported platforms, header-only use of required wrappers, library builds with `_LIBCPP_BUILDING_LIBRARY`, and numeric/time/money tests under non-C locales.
