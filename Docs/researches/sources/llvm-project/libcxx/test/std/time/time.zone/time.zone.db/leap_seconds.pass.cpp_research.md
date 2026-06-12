# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.db/leap_seconds.pass.cpp

## Purpose
Checks that the loaded tzdb leap-second table contains the Standard-listed leap seconds from 1972-07-01 through 2017-01-01.

## Important APIs/Data Structures
Defines a `std::array` of `(sys_seconds, seconds)` pairs and compares it against `std::chrono::get_tzdb().leap_seconds`, using each `leap_second`'s `date()` and `value()`.

## Control Flow
`main` loads the current tzdb, asserts that the runtime list is at least as large as the expected Standard list, then uses `std::ranges::equal` over a `views::take` prefix.

## Dependencies
Requires C++20, filesystem, localization, and tzdb. Includes `<algorithm>`, `<array>`, `<cassert>`, `<chrono>`, and `<ranges>`.

## Integration Points
Ties libc++'s tzdb parser/data loader to the public `tzdb.leap_seconds` vector and `leap_second` accessors.

## Risks
Future leap seconds may extend the runtime list; the test intentionally accepts extra trailing entries. Ordering changes or parser bugs in prefix entries will fail it.

## Test/Build Signals
Lit skips unsupported tzdb configurations and XFAILs known missing tzdb availability. Passing signals usable tzdb leap-second data.
