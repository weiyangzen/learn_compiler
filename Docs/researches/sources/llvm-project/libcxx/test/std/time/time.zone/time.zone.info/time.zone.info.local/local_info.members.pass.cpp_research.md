# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.info/time.zone.info.local/local_info.members.pass.cpp

## Purpose
Validates the public constants and members of `std::chrono::local_info`.

## Important APIs/Data Structures
Checks static constants `unique == 0`, `nonexistent == 1`, and `ambiguous == 2`. Verifies aggregate status and mutable members `result`, `first`, and `second`.

## Control Flow
`main` takes constexpr references to the constants, performs `static_assert`s, aggregate-initializes a `local_info`, and binds mutable references to all members.

## Dependencies
Requires C++20 but only XFAILs missing experimental tzdb; no filesystem/tzdb runtime is required. Includes `<chrono>`, `<string>`, and `<type_traits>`.

## Integration Points
`local_info` is the return type of `time_zone::get_info(local_time)` and is consumed by ambiguous/nonexistent exception constructors.

## Risks
Designated initialization requires modern C++ mode. The test is member-layout focused and does not validate semantic combinations of `first` and `second`.

## Test/Build Signals
Passing confirms the aggregate shape and constant values required by chrono local-time APIs.
