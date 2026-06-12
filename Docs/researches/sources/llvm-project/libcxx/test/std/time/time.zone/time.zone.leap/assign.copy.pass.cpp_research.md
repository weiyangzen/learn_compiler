# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.leap/assign.copy.pass.cpp

## Purpose
Tests copy assignment for `std::chrono::leap_second`.

## Important APIs/Data Structures
Uses `test_leap_second_create` to construct synthetic `leap_second` objects with distinct dates and values. Checks `date()`, `value()`, and the assignment return type/reference.

## Control Flow
`test()` creates two leap seconds, assigns `a` into `b`, verifies return reference and copied fields, then repeats with `std::move(a)` to ensure rvalues use copy assignment. `main` checks copy-assignability and runs both runtime and `static_assert(test())`.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, concepts, memory, type traits, cassert, and `test_chrono_leap_second.h`.

## Integration Points
Guards value semantics for leap seconds stored in `tzdb.leap_seconds`.

## Risks
Synthetic construction relies on libc++ test support because `leap_second` construction is otherwise not public.

## Test/Build Signals
Passing confirms copy assignment is constexpr-capable, returns `leap_second&`, and preserves date/value.
