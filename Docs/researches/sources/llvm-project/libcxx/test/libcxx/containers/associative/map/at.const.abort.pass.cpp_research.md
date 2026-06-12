# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/map/at.const.abort.pass.cpp

## Purpose
Checks that const `std::map::at` aborts rather than throwing when exceptions are disabled and the key is absent.

## Important APIs/Data Structures
Uses `std::map<int,int> const`, `std::signal`, `SIGABRT`, and `std::_Exit`.

## Control Flow
Installs a SIGABRT handler that exits successfully, constructs an empty const map, and calls `map.at(1)`. Falling through returns failure.

## Dependencies
Includes `<csignal>`, `<cstdlib>`, `<map>`, and `test_macros.h`; requires `no-exceptions`.

## Integration Points
Covers the const overload of the exception-disabled missing-key path.

## Risks
Same signal and platform caveats as the non-const test; only absent-key behavior is covered.

## Test/Build Signals
Runtime pass is the expected abort converted into process success by the signal handler.
