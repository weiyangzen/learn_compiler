# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/time_members.cc

## Purpose
Implements DragonFly `__timepunct` facet caching and formatting for both narrow and wide character time/date representations.

## Important APIs/Data Structures
Defines `_M_put` for `char` and `wchar_t`, plus `_M_initialize_timepunct` for both character types. It fills `__timepunct_cache` fields such as date/time formats, AM/PM markers, weekday names, and month names.

## Control Flow
`_M_put` delegates to `strftime_l` or `wcsftime_l` using `_M_c_locale_timepunct`. Initialization lazily allocates `_M_data`, then either seeds all fields with hardcoded `"C"` defaults or clones the supplied locale and fetches strings via `nl_langinfo_l`. The wide-char path converts multibyte langinfo results to wide strings with `mbstowcs_l` and stores heap-allocated copies; the destructor path in the same file frees every allocated cache entry.

## Dependencies
Depends on `<langinfo.h>`, `<xlocale.h>`, `<ctime>`, `<cwchar>`, locale cloning helpers, and the `__timepunct_cache` internal structure.

## Integration Points
Backs locale-aware time formatting for streams and facets on DragonFly. It works together with `time_members.h` for ownership and constructor safety.

## Risks
The wide path has substantial allocation and conversion work, so leaks or partial initialization are real concerns. The use of `nl_langinfo_l` means correctness also depends on the underlying locale database and on preserving the cloned locale handle for the facet's lifetime.

## Test/Build Signals
Build signal: DragonFly time backend. Test signal: `time_put`/`time_get` style locale tests, especially around named locales and wide-character formats, are the strongest validators.
