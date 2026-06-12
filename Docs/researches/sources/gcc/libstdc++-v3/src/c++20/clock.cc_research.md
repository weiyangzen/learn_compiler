# Research: sources/gcc/libstdc++-v3/src/c++20/clock.cc

## Purpose
Implements `std::chrono::tai_clock::now()` and `gps_clock::now()` for C++20 chrono support.

## Important APIs/Data Structures
- `time_point<tai_clock> tai_clock::now()`
- `time_point<gps_clock> gps_clock::now()`
- Both route through `utc_clock::now()` and `from_utc(...)`.

## Control Flow
Within `chrono`, both `now()` functions simply fetch the current UTC time and convert it into the target clock. The code is compiled only when both `__glibcxx_chrono_cxx20` and `_GLIBCXX_HOSTED` are true.

## Dependencies
- Includes `<chrono>`.
- Depends on chrono clock conversion machinery declared in the library headers.

## Integration Points
This file is the runtime bridge that makes the standard clock APIs callable instead of header-only declarations. It integrates directly with the rest of libstdc++ chrono’s UTC-based time-zone and leap-second infrastructure.

## Risks
- Both functions are currently thin wrappers with TODOs for better platform integration, so precision and source-of-truth behavior may be constrained by UTC clock support.
- Linux `CLOCK_TAI` support is noted as missing.

## Test/Build Signals
- Build gate: `__glibcxx_chrono_cxx20 && _GLIBCXX_HOSTED`.
- The Makefiles list `clock.cc` in the hosted C++20 runtime sources.
