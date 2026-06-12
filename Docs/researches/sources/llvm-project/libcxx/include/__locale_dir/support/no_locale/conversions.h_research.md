# Research: sources/llvm-project/libcxx/include/__locale_dir/support/no_locale/conversions.h

## Purpose

`support/no_locale/conversions.h` supplies multibyte and wide-character conversion wrappers that ignore the locale argument.

## Important APIs and Data Structures

- `__mb_len_max` returns `MB_CUR_MAX`.
- Wide-character wrappers include `__btowc`, `__wctob`, `__wcsnrtombs`, `__wcrtomb`, `__mbsnrtowcs`, `__mbrtowc`, `__mbtowc`, `__mbrlen`, and `__mbsrtowcs`.
- All wrappers use `std::__locale::__locale_t` only to satisfy the normalized signature.

## Control Flow

Each function forwards to the global or `std::` C conversion function and ignores `__locale_t`. Non-standard `wcsnrtombs` and `mbsnrtowcs` are called when wide-character support is enabled.

## Dependencies

The header depends on size types, `mbstate_t`, cstdlib, and `<cwchar>` when wide characters are enabled.

## Integration Points

LLVM libc support includes this file, and other reduced-locale platforms can compose it with their own lifecycle wrappers.

## Risks

Conversion behavior follows the process/current C locale rather than the supplied locale object. Non-standard conversion functions may not be present on every reduced platform.

## Test and Build Signals

Signals include no-locale builds with and without wide-character support, multibyte conversion smoke tests, and compile coverage for non-standard conversion functions on selected targets.
