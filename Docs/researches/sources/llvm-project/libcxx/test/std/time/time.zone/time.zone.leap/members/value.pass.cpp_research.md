# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.leap/members/value.pass.cpp

## Purpose
Tests `std::chrono::leap_second::value() const noexcept`.

## Important APIs/Data Structures
Uses synthetic and real `leap_second` objects, checking that `value()` returns `std::chrono::seconds`.

## Control Flow
The helper compares `value()` to an expected `seconds` value and checks `noexcept`. `main` runs compile-time synthetic tests and a runtime check against the first loaded tzdb leap second.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, concepts, cassert, `test_macros.h`, and `test_chrono_leap_second.h`.

## Integration Points
Guards the public leap-second adjustment accessor used by leap-second table consumers.

## Risks
Assumes the runtime tzdb has leap-second entries. Synthetic object creation is test-helper dependent.

## Test/Build Signals
Passing confirms `value()` type, value, constexpr behavior, and no-throw status.
