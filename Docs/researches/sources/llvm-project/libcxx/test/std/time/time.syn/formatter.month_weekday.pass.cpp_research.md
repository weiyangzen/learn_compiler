# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.month_weekday.pass.cpp

## Purpose
This test validates `std::formatter<std::chrono::month_weekday, CharT>`, including formatting of the month and indexed weekday components. It covers default rendering for combinations of invalid month, weekday, and index; exception behavior for invalid named components; localized month and weekday specifiers; invalid conversion types; and parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::month_weekday`, `std::chrono::month`, `std::chrono::weekday`, and `std::chrono::weekday_indexed`.
- Month specifiers `%b`, `%B`, `%h`, `%m`, `%Om`.
- Weekday specifiers `%u`, `%Ou`, `%w`, `%Ow`, `%a`, `%A`.
- Invalid examples including month `0`, weekday `8`, and index `0`.
- Locale branches for French and Japanese output across multiple supported platforms.

## Control Flow
`test_no_chrono_specs` enumerates invalid component combinations and validates the exact default diagnostic layout such as `month/weekday[index]`, including fill/alignment. `test_invalid_values` checks that weekday-name specifiers throw for invalid weekdays and month-name specifiers throw for invalid months. `test_valid_month` verifies month formatting while holding a valid indexed Sunday; `test_valid_weekday` verifies weekday formatting while holding a valid month. `test_valid_values` runs both, and `test` adds invalid-type and parser-error coverage before `main` executes narrow and optional wide-character variants.

## Dependencies
The file uses `<chrono>`, `<format>`, `<locale>`, and libc++ formatter test headers. Lit metadata disables pre-C++20 modes, no-localization, and the GCC always-inline issue; it XFAILs missing floating-point `to_chars` and requires French and Japanese UTF-8 locales.

## Integration Points
`month_weekday` combines the standalone month and weekday formatter behavior with `weekday_indexed` validation. It sits between primitive component tests and larger calendar object formatter tests, ensuring composite formatter plumbing propagates both component names and invalid diagnostics.

## Risks
There are several independent validity dimensions: month validity, weekday validity, and weekday index validity. A formatter change can easily fix one path while regressing another. Locale output is platform-sensitive for both month and weekday names, and alternate Japanese digits are only expected on some platforms.

## Test/Build Signals
Passing indicates correct default diagnostics for invalid composites, correct localized month and weekday specifiers, correct exception behavior for name specifiers, and consistent parser errors. Failures should be triaged by component: default formatting, month conversion, weekday conversion, or locale table behavior.
