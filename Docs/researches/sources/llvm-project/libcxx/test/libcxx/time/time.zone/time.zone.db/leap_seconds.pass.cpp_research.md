# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.db/leap_seconds.pass.cpp

## Purpose
Tests libc++'s internal IANA leap-second file parser and storage in `tzdb::leap_seconds`.

## Important APIs/Data Structures
`std::chrono::reload_tzdb`, `tzdb::leap_seconds`, `leap_second::date`, `leap_second::value`, fake `leap-seconds.list`, and `__libcpp_tzdb_directory` override.

## Control Flow
Invalid inputs are written and checked for exact `std::runtime_error` messages. Valid data is parsed, sorted, and compared against expected dates and positive/negative leap values, including a maximum accepted parser value.

## Dependencies
Uses chrono, fstream, filesystem test helpers, assertion macros, concat macros, and `test_tzdb.h`.

## Integration Points
Covers non-public tzdb parsing behavior that feeds public leap-second chrono APIs.

## Risks
Exact parser diagnostics are brittle. The test also relies on the IANA leap-second epoch of 1900-01-01 and libc++'s synthetic directory hook.

## Test/Build Signals
Requires C++20 and tzdb support. Passing indicates parser validation, sorting, value differencing, and epoch conversion work.
