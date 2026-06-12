# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.utc_time.pass.cpp

## Purpose

This libc++ conformance test validates `std::formatter<std::chrono::utc_time<Duration>, charT>` for C++20 chrono formatting. It checks default formatting, chrono conversion specifiers, localized formatting through `{:L...}`, subsecond precision, UTC/leap-second behavior, time-zone fields, malformed format strings, and both narrow and wide character instantiations.

## Important APIs/Data Structures

- `std::chrono::utc_time<Duration>` and `std::chrono::utc_seconds` are the tested data types.
- `std::format` chrono formatter behavior is exercised indirectly through `check`, `check_exception`, and `check_invalid_types` from `formatter_tests.h`.
- `std::locale`, `LOCALE_fr_FR_UTF_8`, and `LOCALE_ja_JP_UTF_8` drive global and supplied locale scenarios.
- Format specifier coverage includes year fields (`%C`, `%y`, `%Y`, `E`/`O` variants), month/day fields (`%b`, `%B`, `%m`, `%d`, `%e`), weekday/week fields (`%a`, `%A`, `%u`, `%U`, `%V`, `%w`, `%W`), date/time compounds (`%D`, `%F`, `%x`, `%X`, `%r`, `%R`, `%T`), fractional seconds, AM/PM, and zone/leap-second fields (`%Z`, `%z`).

## Control Flow

`main` invokes `test<char>()` and, unless wide characters are disabled, `test<wchar_t>()`. The templated test dispatches through focused helpers for default output, year, month, day, weekday, day-of-year, week, ISO week, date, time, date-time, time-zone, and UTC transition cases. Each helper sets the global locale when required, runs non-localized, global-locale, and supplied-locale checks, then restores the classic locale. The final section verifies unsupported conversion specifiers and parse errors.

## Dependencies

The test includes `<chrono>`, `<format>`, `<locale>`, and libc++ test headers: `formatter_tests.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. It depends on French and Japanese UTF-8 locales, filesystem and tzdb availability, and libc++ experimental tzdb support. The expected strings are heavily conditioned for operating-system locale-library differences.

## Integration Points

This file integrates with libc++'s lit test suite under `std/time/time.syn` and targets the `<chrono>` formatter specialization. It shares helper macros such as `SV` and common formatter assertion utilities with adjacent chrono formatter tests. It also interacts with the chrono time-zone database because `utc_time` formatting must account for UTC-to-civil conversion and leap-second offsets.

## Risks

The biggest risks are locale instability and platform differences in alternative era/numeric output, especially Japanese calendar data and French date/time spellings. Time-zone database availability can change whether the test is runnable at all. Leap-second and UTC transition expectations are sensitive to implementation details in chrono's tzdb support. The test also carries an expected failure for missing floating-point `to_chars`, even though the file notes this should not be necessary.

## Test/Build Signals

Lit metadata marks the file unsupported before C++20, without filesystem/localization/tzdb, and for `GCC-ALWAYS_INLINE-FIXME`. It is `XFAIL` when floating-point `to_chars`, experimental tzdb, or tzdb availability is missing. It requires `locale.fr_FR.UTF-8` and `locale.ja_JP.UTF-8`. Passing signals correct chrono formatter parsing and rendering for `utc_time` across character types, locales, fractional durations, and UTC-specific fields.
