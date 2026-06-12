# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.utc/time.clock.utc.members/from_sys.pass.cpp

## Purpose
Tests `utc_clock::from_sys` adjustment by leap seconds, including positive and negative transitions.

## Important APIs/Data Structures
`std::chrono::utc_clock::from_sys`, `sys_time`, `utc_time`, fake tzdb files, and helper `test_leap_seconds`.

## Control Flow
The test writes a synthetic leap-second list, converts selected system times with `from_sys`, subtracts the original system duration, and checks the expected elapsed leap-second offset before, at, and after each transition.

## Dependencies
Includes chrono, fstream, string utilities, filesystem helpers, assertion helpers, and `test_tzdb.h`.

## Integration Points
Verifies the system-to-UTC direction of libc++ UTC clock conversion against tzdb leap data.

## Risks
Uses fake leap data and depends on libc++'s test hook for the tzdb directory. It does not call `reload_tzdb` directly in `write`, so conversion must trigger or use the current test database as intended.

## Test/Build Signals
C++20 plus filesystem/localization/tzdb are required. Passing indicates leap offsets are applied correctly at exact transition instants.
