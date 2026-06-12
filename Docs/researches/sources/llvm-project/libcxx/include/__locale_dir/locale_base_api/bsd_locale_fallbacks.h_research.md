# Research: sources/llvm-project/libcxx/include/__locale_dir/locale_base_api/bsd_locale_fallbacks.h

## Purpose

`bsd_locale_fallbacks.h` supplies BSD-style locale-aware C function fallbacks for platforms that lack some `*_l` APIs.

## Important APIs and Data Structures

- `__locale_guard` temporarily installs a `locale_t` with `uselocale` and restores the previous locale.
- `__libcpp_mb_cur_max_l`, multibyte conversion wrappers, `__libcpp_localeconv_l`, and `__libcpp_mbsrtowcs_l` call standard C functions under the guard.
- `__libcpp_snprintf_l` and `__libcpp_asprintf_l` wrap `vsnprintf` and `vasprintf` under the guard.

## Control Flow

Each helper constructs `__locale_guard`, calls a locale-sensitive global C function, and restores the old thread locale on scope exit. Variadic formatting helpers build a `va_list`, guard the locale, call the C function, then end the `va_list`.

## Dependencies

The file depends on `<locale.h>`, `<stdarg.h>`, `<stdio.h>`, `<stdlib.h>`, and wide-character headers when available.

## Integration Points

The generic fallback in `locale_base_api.h` calls these helpers to implement the normalized `std::__locale` API when direct platform `*_l` functions are absent.

## Risks

The approach temporarily changes the thread locale, so correctness depends on `uselocale` being thread-local and successfully restorable. Returned `lconv*` data may reference C library storage with lifetime and mutation constraints.

## Test and Build Signals

Signals include fallback-platform builds, locale-sensitive multibyte conversion tests, formatting tests under non-C locales, and no leaks or stale locale state after guarded calls.
