# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/map/at.abort.pass.cpp

## Purpose
Checks that non-const `std::map::at` aborts rather than throwing when exceptions are disabled and the key is absent.

## Important APIs/Data Structures
Uses `std::map<int,int>`, `std::signal`, `SIGABRT`, and `std::_Exit`.

## Control Flow
Installs a SIGABRT handler that exits successfully, constructs an empty map, and calls `map.at(1)`. If no abort occurs, `main` returns failure.

## Dependencies
Includes `<csignal>`, `<cstdlib>`, `<map>`, and `test_macros.h`; requires `no-exceptions`.

## Integration Points
Covers the exception-disabled error path for associative container bounds checking.

## Risks
Signal handling and abort behavior are platform-sensitive. It only validates missing-key behavior, not present-key lookup.

## Test/Build Signals
Runtime pass occurs only through the SIGABRT handler returning `EXIT_SUCCESS`.
