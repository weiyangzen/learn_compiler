# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.assign/copy.pass.cpp

## Purpose
Exercises copy assignment for `std::variant`, including deleted participation, triviality propagation, same-index and different-index assignment, valueless states, throwing alternatives, and constexpr support.

## Important APIs/Data Structures
`std::variant::operator=(variant const&)`, `std::in_place_index`, `std::in_place_type`, `std::get`, `valueless_by_exception`, type traits for copy assignability/triviality, and helper types such as `CopyAssign`, `CopyThrows`, `CopyCannotThrow`, `MoveThrows`, and `MakeEmptyT`.

## Control Flow
The file defines capability and instrumentation types, then separates SFINAE/noexcept checks, empty/non-empty valueless cases, same-index assignment, different-index assignment, throwing assignment, and constexpr copy-assignment tests. `main` executes runtime paths and static-asserts constexpr paths where supported.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<string>`, `<cassert>`, `test_macros.h`, and exception guards. It carries a local `makeEmpty` helper rather than relying on broader project context.

## Integration Points
Targets libc++ conformance for assignment semantics and P0602R4 triviality propagation. It also verifies the public `variant_npos`/valueless behavior through assignment-induced failures.

## Risks
The throwing sections encode strong/basic exception-safety expectations and alive counters, which are easy to break when changing storage or visitation internals. Triviality assertions are platform-sensitive around compiler traits.

## Test/Build Signals
C++17+ `.pass.cpp`; combines compile-time traits, runtime asserts, guarded exception tests, and C++20 constexpr static assertions.
