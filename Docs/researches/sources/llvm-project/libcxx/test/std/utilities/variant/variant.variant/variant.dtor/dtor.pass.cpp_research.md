# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.dtor/dtor.pass.cpp

## Purpose
Tests `std::variant` destructor behavior and trivial-destructor propagation.

## Important APIs/Data Structures
`std::variant` destructor, `std::is_trivially_destructible`, `std::in_place_index`, and local alternatives `NonTDtor`, `NonTDtor1`, and `TDtor` that count destruction or preserve trivial destruction.

## Control Flow
`test()` first checks a variant of trivially destructible alternatives, then scopes variants holding each alternative and verifies only the active non-trivial destructor increments its counter.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms that libc++ destroys exactly the active alternative and that variant's destructor trait mirrors its alternatives.

## Risks
Incorrect active-index tracking can destroy the wrong union member or skip destruction. C++20 constexpr destructor support changes how much of this can be statically checked.

## Test/Build Signals
C++17+ `.pass.cpp`; runtime assertions always run, and `static_assert(test())` runs in C++20 and later.
