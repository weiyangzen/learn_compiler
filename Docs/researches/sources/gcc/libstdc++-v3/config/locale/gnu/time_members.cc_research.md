# Research: sources/gcc/libstdc++-v3/config/locale/gnu/time_members.cc

## Purpose
Implements the GNU `__timepunct` backend used internally by `time_get` and `time_put` to cache locale-specific date/time format strings and textual names.

## Important APIs/Data Structures
- `__timepunct<char>::_M_put` and `__timepunct<wchar_t>::_M_put` format `tm` values with locale-aware `strftime`/`wcsftime` variants.
- `__timepunct<char>::_M_initialize_timepunct` and `__timepunct<wchar_t>::_M_initialize_timepunct` fill `__timepunct_cache`.
- `__timepunct_cache` stores date/time formats, era formats, AM/PM strings, and day/month names.

## Control Flow
- `_M_put` prefers `__strftime_l` / `__wcsftime_l`; on older glibc it temporarily switches global locale state with `setlocale`, formats, restores the prior locale, and guarantees null termination on failure.
- The C-locale path installs hard-coded English day/month names and standard `%m/%d/%y`, `%H:%M:%S`, and related format strings.
- The named-locale path clones the locale handle and reads format strings and textual names through `__nl_langinfo_l`.
- The wide-character path uses GNU `_NL_W*` entries directly instead of runtime multibyte conversion.

## Dependencies
- `<locale>` and `<bits/c++locale_internal.h>`.
- GNU locale APIs/constants such as `__strftime_l`, `__wcsftime_l`, `__nl_langinfo_l`, `D_FMT`, `DAY_1`, and `_NL_WD_FMT`.

## Integration Points
- Supplies the cached locale data used by the internal `__timepunct` wrapper behind public `time_get` and `time_put`.
- Works with `config/locale/gnu/time_members.h`, which owns object lifetime and locale-handle cleanup.

## Risks
- Older-glibc fallback formatting mutates process-global locale state.
- The implementation assumes locale-owned strings remain valid for the lifetime of the cloned locale handle.
- Mismatches between cached format strings and parser expectations can break localized time parsing subtly.

## Test/Build Signals
- Build coverage depends on GNU locale APIs and `_GLIBCXX_USE_WCHAR_T` for the wide path.
- Good regression tests exercise C and named locales, AM/PM handling, era formats, and zero-length `strftime` cases.
