# Research: sources/llvm-project/libcxx/include/__filesystem/space_info.h

## Purpose
This header defines the return value type for filesystem space queries.

## Important APIs/Data Structures
`struct space_info` contains `uintmax_t capacity`, `free`, and `available`. In C++20 it has defaulted equality.

## Control Flow
The struct is passive data with no runtime logic.

## Dependencies
It depends on `<__config>` and `<cstdint>`.

## Integration Points
`operations.h` returns `space_info` from `space(path)` and forwards to exported `__space`.

## Risks
Fields reflect platform filesystem statistics; `free` and `available` can differ based on privileges or quotas. Sentinel/error values are handled by implementation code outside this header.

## Test/Build Signals
Tests should cover field population from `space`, error-code overloads, and C++20 equality availability.
