# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.local_time.pass.cpp

## Purpose
This test validates formatting for `std::chrono::local_time<Duration>` and its `local_seconds` alias. It exercises default local-time output, civil date decomposition, localized alternate representations, time-of-day formatting, date/time composite specifiers, invalid conversion types, and parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::local_time<Duration>` and `std::chrono::local_seconds`, with epoch-like zero displayed as `1970-01-01 00:00:00`.
- Chrono specifiers for year (`%C`, `%Y`, `%EY`), month (`%b`, `%B`, `%m`), day (`%d`, `%e`), weekday (`%a`, `%A`, `%u`, `%w`), day-of-year (`%j`), week (`%U`, `%W`), ISO week (`%g`, `%G`, `%V`), date (`%D`, `%F`, `%x`, `%Ex`), time (`%H`, `%M`, `%S`, `%T`, `%X`, `%r`), and date-time (`%c`, `%Ec`).
- `std::locale` plus French global and Japanese explicit locale paths.
- Test harness `SV`, `check`, `check_exception`, and `check_invalid_types`.

## Control Flow
`test_no_chrono_specs` validates default formatting for boundary-like second counts, negative durations around the epoch, positive 2000/2038/range cases, and milliseconds. The grouped `test_valid_values_*` helpers each construct a format string for one chrono specifier family and compare C-locale, global French locale, and Japanese explicit-locale outputs. `test_valid_values` runs all groups, and `test` adds invalid-type and malformed-format checks before `main` repeats the process for narrow and optional wide characters.

## Dependencies
The file includes `<chrono>`, `<format>`, locale support, and libc++ test headers. Lit metadata disables pre-C++20 modes, no-localization, and the GCC always-inline issue; it XFAILs missing floating-point `to_chars` and requires `fr_FR.UTF-8` plus `ja_JP.UTF-8`.

## Integration Points
`local_time` is the timezone-neutral local-clock counterpart to `sys_time`. This file shares most test structure with `formatter.sys_time.pass.cpp`, differing mainly in the semantic clock type and in not exercising timezone offset/name specifiers.

## Risks
Because `local_time` has no timezone binding, implementers must avoid accidental conversion through the current system timezone. Locale tables differ across operating systems, so expected strings are branched for known platform behavior. Week-number and ISO-week checks are sensitive to calendar algorithms around year boundaries.

## Test/Build Signals
Passing indicates that local-time formatting decomposes durations into civil fields correctly, honors locale modifiers, handles fractional seconds, rejects unsupported specifiers, and reports parser errors. Failures in locale-specific branches often indicate platform locale data differences or formatter locale integration changes.
