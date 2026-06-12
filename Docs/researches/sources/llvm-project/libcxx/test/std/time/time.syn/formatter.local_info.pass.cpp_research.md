# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.local_info.pass.cpp

## Purpose
This file tests `std::formatter<std::chrono::local_info, CharT>`, primarily for libc++'s own stream-style rendering of `local_info` because the C++ standard leaves the output format unspecified. It also verifies invalid chrono conversion types for the type.

## Important APIs/Data Structures
- `std::chrono::local_info`, including `unique`, `nonexistent`, `ambiguous`, and out-of-range result codes.
- `std::chrono::sys_info` embedded in `local_info`, with begin/end intervals, UTC offsets, save offsets, and abbreviations.
- `std::chrono::sys_seconds::min()` and `max()` plus explicit `sys_days` conversions from `year_month_day`.
- Test helpers `check` and `check_invalid_types`.

## Control Flow
`main` runs `test` for `char` and conditionally `wchar_t`. `test` calls `test_no_chrono_specs`, which is compiled only under `_LIBCPP_VERSION`; inside that block it sets the French global locale, constructs representative `local_info` objects, verifies the exact libc++ string output for known and unknown result states, and restores the classic locale. The remaining `test` body checks that chrono conversion specs are rejected for `local_info`.

## Dependencies
The source depends on chrono timezone structures from `<chrono>`, formatting from `<format>`, and locale support. It includes libc++ harness headers `formatter_tests.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. Lit metadata excludes pre-C++20 modes, no-localization, and a GCC always-inline issue; it XFAILs missing floating-point `to_chars` and missing libc++ experimental tzdb, and requires `fr_FR.UTF-8`.

## Integration Points
`local_info` is produced by timezone lookup APIs when mapping local times to system times. This formatter test integrates with the timezone database feature surface but keeps data synthetic, so it can verify formatting without querying named time zones.

## Risks
The standard does not specify the default string layout, so exact output checks are intentionally libc++-specific and guarded by `_LIBCPP_VERSION`. Any implementation change to `operator<<`-style rendering of `local_info` can require coordinated test updates. Time range endpoints rely on libc++'s civil formatting of extreme `sys_seconds` values.

## Test/Build Signals
Passing this test confirms libc++'s formatter delegates or matches the library's `local_info` textual representation and rejects unsupported chrono specs. Skips/XFAILs are expected in environments without localization or timezone database support.
