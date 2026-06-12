# Research: sources/llvm-project/libcxx/include/__locale_dir/support/fuchsia.h

## Purpose

`support/fuchsia.h` implements the locale base API for Fuchsia, combining locale lifecycle wrappers, guarded global C calls, and no-locale fallbacks for missing character/number functions.

## Important APIs and Data Structures

- `__locale_guard` temporarily installs a `locale_t`.
- `_LIBCPP_*_MASK` macros and `__locale_t` define the platform locale representation.
- Library-build wrappers cover locale management, `localeconv`, multibyte conversion, and C-locale formatting.
- `__snprintf` and `__asprintf` guard the locale while calling `std::snprintf` and `asprintf`.
- The file includes no-locale `characters.h` and `strtonum.h` for missing pieces.

## Control Flow

Locale-sensitive global functions are wrapped in `__locale_guard`. Functions directly supported by Fuchsia's C library are forwarded or guarded locally; unavailable areas are filled by included no-locale wrappers that ignore the locale argument.

## Dependencies

The header depends on C locale, stdio/cstdlib/cwchar facilities, `std::forward`, and the no-locale support headers.

## Integration Points

`locale_base_api.h` selects this implementation for `__Fuchsia__`. Higher-level facets call the same `std::__locale` names as on other platforms.

## Risks

No-locale fallbacks mean some operations ignore the requested locale. Guarded global calls rely on thread-local `uselocale` semantics. Non-standard `asprintf`, `wcsnrtombs`, and `mbsnrtowcs` availability matters.

## Test and Build Signals

Signals include Fuchsia localization builds, numeric conversion tests showing no-locale behavior where expected, multibyte conversion tests, and locale restoration checks.
