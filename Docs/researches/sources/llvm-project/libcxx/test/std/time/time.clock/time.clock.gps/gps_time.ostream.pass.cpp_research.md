# Research: sources/llvm-project/libcxx/test/std/time/time.clock/time.clock.gps/gps_time.ostream.pass.cpp

## Purpose
This libc++ conformance test validates `std::chrono::gps_clock` gps_time.ostream conformance against the C++ chrono specification.

## Important APIs/Data Structures
Primary APIs/data structures are `gps_time`, `operator<<`, `std::basic_stringstream`, `locale-sensitive formatting`. Local aliases/helpers are no local aliases beyond direct standard-library names.

## Control Flow
Helper functions stream chrono values through C, French, and Japanese locales for `char` and, when enabled, `wchar_t`; assertion blocks compare the exact formatted strings.

## Dependencies
Direct includes are `<chrono>`, `<cassert>`, `<ratio>`, `<sstream>`, `"make_string.h"`, `"platform_support.h"`, `"test_macros.h"`. Libc++ test support dependencies are `make_string.h`, `platform_support.h`, `test_macros.h`.

## Integration Points
Integrated through the C++20 time-zone-enabled clock tests for `gps_clock`; it depends on tzdb/leap-second support and interoperates with `utc_clock`, `sys_time`, and formatted chrono output.

## Risks
Formatting tests are sensitive to locale database differences, fractional-duration precision, invalid-date wording, and platform-specific month/weekday spellings; availability directives are part of the risk control.

## Test/Build Signals
lit directives: `REQUIRES: std-at-least-c++20`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME`; `XFAIL: availability-fp_to_chars-missing`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; `REQUIRES: locale.fr_FR.UTF-8`; `REQUIRES: locale.ja_JP.UTF-8`; expected result is successful compile and execution; 0 `static_assert` checks; 33 runtime/test-macro assertions; 164 source lines.
