# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.timezone/time.zone.members/assert.to_sys.pass.cpp

## Purpose
Checks hardening assertions for `time_zone::to_sys(local_time)` boundary underflow and overflow.

## Important APIs/Data Structures
`std::chrono::locate_zone`, `time_zone::to_sys`, `local_seconds::min/max`, fixed-offset zones, and assertion helpers.

## Control Flow
Using `Etc/GMT-1` and `Etc/GMT+1`, the test converts extreme local times that would fall outside system clock limits and expects assertion failures.

## Dependencies
Includes chrono and `check_assertion.h`; requires C++20 tzdb, unix headers, and hardening mode.

## Integration Points
Protects local-to-system timezone conversion without the `choose` disambiguation parameter.

## Risks
Uses fixed-zone names and libc++ assertion text. It does not test ambiguous/nonexistent local-time exceptions.

## Test/Build Signals
Passing indicates libc++ guards against representational boundary errors in `to_sys`.
