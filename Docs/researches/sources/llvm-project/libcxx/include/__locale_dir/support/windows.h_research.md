# Research: sources/llvm-project/libcxx/include/__locale_dir/support/windows.h

## Purpose

`support/windows.h` implements the locale base API for MSVCRT-like targets, adapting Windows `_locale_t` and underscored C runtime functions to libc++'s `std::__locale` interface.

## Important APIs and Data Structures

- `__lconv_storage` owns string copies for `lconv` fields so returned pointers remain stable.
- `class __locale_t` wraps `::_locale_t`, the locale name, and optional cached `lconv` storage.
- `_CATMASK` and `_LIBCPP_*_MASK` define category masks.
- Wrappers cover locale lifecycle, `strto*`, ctype/collation, wide-character APIs, `strftime`, multibyte conversion exports, `__snprintf`, and `__asprintf`.
- Library builds define `__locale_guard` to enable per-thread locale mode and restore global locale strings.

## Control Flow

Inline wrappers call Windows `_foo_l` functions where available; some functions are exported for implementation elsewhere, especially on older MSVCRT/MinGW paths. `__locale_guard` compares the desired locale with current `LC_ALL`, saves/restores the previous locale string, and restores thread-locale configuration in its destructor.

## Dependencies

The header depends on Windows CRT locale, ctype, stdio, stdlib, string, time headers, `std::string`, and libc++ ABI/export macros.

## Integration Points

`locale_base_api.h` selects this file for `_LIBCPP_MSVCRT_LIKE`. Numeric, money, time, and conversion facets call these wrappers uniformly.

## Risks

The custom `__locale_t` has ownership and copy semantics that intentionally do not copy cached `lconv` storage. Locale guard behavior relies on Windows CRT thread-locale APIs and semicolon-separated `LC_ALL` strings. Older MinGW/MSVCRT versions require exported fallback implementations.

## Test and Build Signals

Signals include MSVC and MinGW builds, locale construction/destruction tests, `lconv` lifetime tests, old CRT fallback link tests, multibyte conversion tests, and formatted output tests through exported `__snprintf`/`__asprintf`.
