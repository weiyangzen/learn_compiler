# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.hh_mm_ss.pass.cpp

## Purpose
This test validates `std::formatter<std::chrono::hh_mm_ss<std::chrono::duration<Rep, Period>>, CharT>`. It focuses on formatting a decomposed time-of-day duration, including default output, fill/alignment behavior, localized decimal separators, negative durations, fractional precision, invalid hour handling, and format parser errors.

## Important APIs/Data Structures
- `std::chrono::hh_mm_ss<Duration>` constructed from seconds, milliseconds, picoseconds, and floating-point durations.
- Time specifiers `%H`, `%OH`, `%I`, `%OI`, `%M`, `%OM`, `%S`, `%OS`, `%p`, `%R`, `%T`, `%r`, `%X`, and `%EX`.
- `std::chrono` duration literals and `std::chrono::duration<std::int64_t, std::pico>` for high precision fractional seconds.
- Test harness helpers `check`, `check_exception`, `check_invalid_types`, `SV`, and locale macros.

## Control Flow
`main` invokes `test` for narrow and optionally wide characters. `test_no_chrono_specs` verifies default formatting and ordinary format alignment without chrono specifiers. `test_valid_values` constructs a large composite format string and checks zero, PM, negative, fractional, and floating-point duration cases under C-locale formatting, French global locale formatting, and Japanese explicit-locale formatting. `test_invalid_values` verifies that hour-dependent specifiers throw when the hour component is outside the valid time-of-day range. `test` then checks unsupported conversion types and malformed chrono format strings.

## Dependencies
The file includes `<chrono>`, `<format>`, `<locale>`, `<ratio>`, and local libc++ test headers. Lit metadata requires C++20-capable mode via `UNSUPPORTED: c++03, c++11, c++14, c++17`, localization, French and Japanese UTF-8 locales, and excludes the GCC always-inline issue. Missing floating-point `to_chars` is an XFAIL because fractional/floating formatting paths can depend on it.

## Integration Points
This is a pure formatter test for the `hh_mm_ss` helper type used internally and externally for time-of-day decomposition. It complements time-point tests such as `formatter.sys_time.pass.cpp`, which format clock instants and then their time fields through similar `%H/%M/%S` specifiers.

## Risks
The file encodes platform-specific locale behavior for AM/PM and `%r`, especially for French locale output. Fractional seconds are sensitive to duration period and decimal separator handling. Invalid-hour checks are important because `hh_mm_ss` can represent durations outside a 24-hour day even though many chrono specifiers expect a valid clock time.

## Test/Build Signals
Success means libc++ formats `hh_mm_ss` consistently for narrow/wide character contexts, handles localized separators and alternate digits, rejects invalid time-of-day conversions, and preserves standard format alignment. XFAIL on missing `to_chars` points to platform library capability rather than a source-level test defect.
