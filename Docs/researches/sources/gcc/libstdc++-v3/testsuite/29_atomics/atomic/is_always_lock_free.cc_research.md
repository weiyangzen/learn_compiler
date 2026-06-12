# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic/is_always_lock_free.cc

## Purpose
This testcase targets the primary `std::atomic` API surface or one of its specialization-sensitive requirements. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `std::atomic<int*>::is_always_lock_free == (ATOMIC_POINTER_LOCK_FREE == 2)`.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic<S>`, `std::atomic<int*>`. Local helper types: `S`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. Compile-time gating is significant because `static_assert` enforces `std::atomic<int*>::is_always_lock_free == (ATOMIC_POINTER_LOCK_FREE == 2)`.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++17 }`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++17 }`. Compile-time signal: 1 `static_assert` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
