# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic/nonmembers.cc

## Purpose
This testcase targets the primary `std::atomic` API surface or one of its specialization-sensitive requirements. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `std::is_same<decltype(r1), bool>::value, ""`.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic<X>`, `std::atomic<Y>`, `std::atomic<bool>`, `std::atomic<int*>`, `std::atomic<long*>`, `std::atomic<base*>`. Local helper types: `X`, `Y`, `base`, `derived`. Notable APIs exercised: `atomic_is_lock_free`, `atomic_init`, `atomic_store`, `atomic_store_explicit`, `atomic_load`, `atomic_load_explicit`, `atomic_exchange`, `atomic_exchange_explicit`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_strong`, `atomic_compare_exchange_weak_explicit`, `atomic_compare_exchange_strong_explicit`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. Compile-time gating is significant because `static_assert` enforces `std::is_same<decltype(r1), bool>::value, ""` and `std::is_same<decltype(r2), bool>::value, ""`.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++11 }`, `dg-require-atomic-builtins ""`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends. Target-specific `dg-require-*` filters make the outcome meaningful only on configurations advertising the necessary primitive support.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++11 }`, `dg-require-atomic-builtins ""`. Compile-time signal: 8 `static_assert` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
