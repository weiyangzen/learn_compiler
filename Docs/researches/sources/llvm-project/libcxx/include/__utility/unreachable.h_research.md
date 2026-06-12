# Research: sources/llvm-project/libcxx/include/__utility/unreachable.h

## Purpose
Defines internal and public unreachable-code markers.

## Important APIs/Data Structures
`__libcpp_unreachable()` and C++23 `unreachable()` are `[[noreturn]]` functions that assert in debug/hardened builds and then call compiler unreachable intrinsics.

## Control Flow
The function reports an assertion failure if assertions are active, then tells the optimizer control cannot continue.

## Dependencies
Includes `__assert` and `__config`.

## Integration Points
Used after exhaustive switches or impossible control paths to improve optimization and diagnostics; public API is available through `<utility>` in C++23.

## Risks
Calling it on a reachable path is undefined behavior after the assertion path. It should only follow proven impossible states.

## Test/Build Signals
Build tests should verify availability, noreturn behavior, and standard-version gates; runtime tests generally avoid actually reaching it except assertion-specific tests.
