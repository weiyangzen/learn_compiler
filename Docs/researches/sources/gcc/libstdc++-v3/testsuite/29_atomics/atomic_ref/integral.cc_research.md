# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_ref/integral.cc

## Purpose
This testcase targets `std::atomic_ref`, so it validates atomic operations on externally owned storage and the associated type/alignment rules. It is a runtime test, so thread coordination or `VERIFY` checks provide the observable pass/fail signal. One of the explicit checks is `ok`.

## Important APIs/Data Structures
Headers under test: `<atomic>`, `<limits.h>`, `<testsuite_hooks.h>`, `<type_traits>`. Key library types/specializations: `std::atomic_ref<T>`, `std::atomic_ref<int>`, `std::atomic_ref<unsigned short>`, `std::atomic_ref<const int>`, `std::atomic_ref<volatile_<int>`, `std::atomic_ref<volatile_<const int>`. Notable APIs exercised: `load`, `store`, `exchange`, `compare_exchange_weak`, `compare_exchange_strong`, `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor`.

## Control Flow
The test is structured as helper routines such as `constexpr`, and successful compilation of those routines is the main acceptance criterion. Runtime validation uses `VERIFY` to check `ok` and `a.load() == 0`.

## Dependencies
Included headers: `<atomic>`, `<limits.h>`, `<testsuite_hooks.h>`, `<type_traits>`. DejaGNU directives: `dg-do run { target c++20 }`, `dg-require-atomic-cmpxchg-word ""`, `dg-add-options libatomic`. `testsuite_hooks.h` provides the `VERIFY` assertion macro used by runtime tests. `libatomic` may be required on targets where the library does not inline all needed atomic primitives.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends. Because `atomic_ref` aliases external storage, the test also integrates with object layout and cv-qualification rules of the referenced object. Target-specific `dg-require-*` filters make the outcome meaningful only on configurations advertising the necessary primitive support.

## Risks
Runtime coverage can still be scheduler-sensitive, especially when the scenario relies on threads, timeouts, or notification order.

## Test/Build Signals
Directive summary: `dg-do run { target c++20 }`, `dg-require-atomic-cmpxchg-word ""`, `dg-add-options libatomic`. Runtime signal: 8 `VERIFY` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
