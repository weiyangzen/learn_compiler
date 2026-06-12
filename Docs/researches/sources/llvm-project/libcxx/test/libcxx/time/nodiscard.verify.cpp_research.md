# Research: sources/llvm-project/libcxx/test/libcxx/time/nodiscard.verify.cpp

## Purpose
Verifies that chrono functions, operators, literals, calendar types, clocks, time-zone APIs, and C++26 hashing additions are annotated `[[nodiscard]]` where libc++ expects diagnostics.

## Important APIs/Data Structures
Broad coverage of `<chrono>`: durations, time points, clocks, `hh_mm_ss`, calendar date types, timezone database APIs, `time_zone`, `time_zone_link`, `leap_second`, `zoned_traits`, `zoned_time`, and selected hashes in newer standards.

## Control Flow
The file is a `.verify.cpp` diagnostic test. Helper functions intentionally discard return values and pair each discard with `expected-warning` comments. Conditional sections gate APIs by `TEST_STD_VER` and feature macros.

## Dependencies
Includes `<chrono>`, `<ctime>`, `<ratio>`, and `test_macros.h`. Tzdb portions require filesystem, localization, and experimental tzdb availability.

## Integration Points
Acts as a compile-time contract test for libc++ API annotations, preventing accidental removal of nodiscard from value-returning chrono interfaces.

## Risks
High maintenance surface because standards evolve and diagnostics vary. The test must avoid warning expectations for APIs intentionally not nodiscard, such as one `time_zone::to_sys(local_time)` overload.

## Test/Build Signals
Lit excludes no-filesystem, no-localization, and no-tzdb, with XFAILs for missing experimental tzdb/availability. Success means Clang emitted every expected nodiscard warning and no unexpected diagnostics.
