# Research: sources/llvm-project/libcxx/include/__support/xlocale/__posix_l_fallback.h

## Purpose

Provides fallback implementations for POSIX extended-locale functions whose `_l` variants may be missing on a target C library. The wrappers intentionally ignore the locale argument and delegate to the process-global C locale APIs.

## Important APIs and Data Structures

- Types and traits: `tm`
- Functions/operators/helpers: `isdigit_l`, `islower_l`, `isupper_l`, `isxdigit_l`, `toupper_l`, `tolower_l`, `iswctype_l`, `iswalpha_l`, `iswblank_l`, `iswcntrl_l`, `iswdigit_l`, `iswlower_l`, `iswprint_l`, `iswpunct_l`, `iswspace_l`, `iswupper_l`, `iswxdigit_l`, `towupper_l`, `towlower_l`, `strcoll_l`, `strxfrm_l`, `strftime_l`, `wcscoll_l`, `wcsxfrm_l`

## Control Flow

Each `_l` function is a thin inline wrapper that ignores the `locale_t` parameter and calls the matching global C function. Wide-character overloads are compiled only under `_LIBCPP_HAS_WIDE_CHARACTERS`. Conditional surface: `_LIBCPP___SUPPORT_XLOCALE_POSIX_L_FALLBACK_H`, `_LIBCPP_HAS_WIDE_CHARACTERS`, `_LIBCPP_HAS_WIDE_CHARACTERS`, `_LIBCPP_HAS_WIDE_CHARACTERS`.

## Dependencies

Direct includes are `<__config>`, `<ctype.h>`, `<string.h>`, `<time.h>`, `<wchar.h>`, `<wctype.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SUPPORT_XLOCALE_POSIX_L_FALLBACK_H`, `_LIBCPP_HAS_WIDE_CHARACTERS`, `_LIBCPP_HAS_WIDE_CHARACTERS`, `_LIBCPP_HAS_WIDE_CHARACTERS`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by locale, string collation, character classification, and time-formatting code that can call `_l` suffixed APIs uniformly across platforms.

## Risks

Ignoring the `locale_t` argument is intentionally only a fallback; using it on a platform that expects real per-locale behavior can produce incorrect classification, collation, or formatting results.

## Test and Build Signals

Build signals are targets lacking native `_l` functions and wide-character-disabled builds. Runtime signals include classification, collation, transformation, and time-formatting tests matching the process-global C locale fallback semantics.
