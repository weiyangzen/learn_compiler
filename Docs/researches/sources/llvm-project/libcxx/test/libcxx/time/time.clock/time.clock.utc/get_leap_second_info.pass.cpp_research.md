# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.utc/get_leap_second_info.pass.cpp

## Purpose
Validates `std::chrono::get_leap_second_info` using controlled leap-second database contents, including fictional negative leap seconds.

## Important APIs/Data Structures
`get_leap_second_info`, `leap_second_info`, `utc_seconds`, `sys_days`, `reload_tzdb`, and a test override for `std::chrono::__libcpp_tzdb_directory`.

## Control Flow
A scoped filesystem environment provides `tzdata.zi` and `leap-seconds.list`. `write` updates the fake database and reloads tzdb. Tests cover empty leap data, positive leap-second intervals, negative leap-second transitions, and nanosecond edge points around each transition.

## Dependencies
Uses `<chrono>`, `<fstream>`, filesystem test helpers, assertion helpers, concatenation helpers, and `test_tzdb.h`.

## Integration Points
Exercises libc++ UTC clock leap-second interpretation through the public chrono API while isolating it from the host timezone database.

## Risks
Synthetic data intentionally diverges from real IANA history. Correctness depends on reload isolation and on the 1900 epoch used by leap-second files.

## Test/Build Signals
Unsupported before C++20 and without filesystem/localization/tzdb. Passing proves elapsed leap seconds and in-leap-second flags are computed at transition boundaries.
