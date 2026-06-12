# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.sys_info.pass.cpp

## Purpose
This file tests `std::formatter<std::chrono::sys_info, CharT>`. It covers libc++'s default string rendering for timezone transition metadata and the chrono timezone specifiers `%z`, `%Ez`, `%Oz`, and `%Z`.

## Important APIs/Data Structures
- `std::chrono::sys_info` with `begin`, `end`, `offset`, `save`, and `abbrev` fields.
- `std::chrono::sys_seconds`, `std::chrono::sys_days`, and `std::chrono::year_month_day` for interval construction.
- Time-zone format specifiers `%z`, `%Ez`, `%Oz`, and `%Z`.
- Synthetic negative, zero, and positive offsets such as `-2h`, `0s`, and `11h + 15min`.

## Control Flow
`main` runs `test` for `char` and optional `wchar_t`. `test_no_chrono_specs`, guarded by `_LIBCPP_VERSION`, sets a French global locale and checks libc++'s unspecified default rendering for extreme and ordinary `sys_info` intervals. `test_valid_values` builds a compact format string for offset and abbreviation fields, then checks identical output under C-locale, French global locale, and Japanese explicit locale because these specifiers are not localized in the expected data. `test` ends with invalid-type checks limited to the supported timezone specifiers.

## Dependencies
The file requires `<chrono>`, `<format>`, localization, and local formatter harness headers. Lit excludes pre-C++20 modes and no-localization, XFAILs missing floating-point `to_chars` and missing libc++ experimental tzdb, and requires French and Japanese UTF-8 locales.

## Integration Points
`sys_info` is the metadata type returned by timezone database lookups and is embedded inside `local_info`. This formatter test verifies both direct `sys_info` formatting and the offset/abbreviation specifiers that higher-level zoned-time formatting depends on.

## Risks
Default `sys_info` output is not standardized, so the exact string checks are guarded for libc++ and may need adjustment when libc++ changes its stream output. Offset formatting must handle sign, colon insertion for `%Ez`/`%Oz`, and non-hour offsets. The test relies on tzdb feature availability even though it uses synthetic objects.

## Test/Build Signals
Passing confirms default libc++ `sys_info` text, numeric UTC offset formatting, abbreviation output, and invalid conversion rejection. XFAIL/skip outcomes usually mean missing tzdb or locale infrastructure rather than a bad formatter algorithm.
