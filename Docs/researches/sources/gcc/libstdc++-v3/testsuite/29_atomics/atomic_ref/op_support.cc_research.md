# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_ref/op_support.cc

## Purpose
This testcase targets `std::atomic_ref`, so it validates atomic operations on externally owned storage and the associated type/alignment rules. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `!HAS(a = t)`.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic_ref<std::remove_cv_t<T>`, `std::atomic_ref<T>`. Local helper types: `S`. Notable APIs exercised: `store`, `exchange`, `compare_exchange_weak`, `compare_exchange_strong`, `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor`.

## Control Flow
`main` is the runtime entry point and dispatches helper routines in source order: `constexpr`. Compile-time gating is significant because `static_assert` enforces `!HAS(a = t)` and `!HAS(a.store(t))`.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++20 }`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends. Because `atomic_ref` aliases external storage, the test also integrates with object layout and cv-qualification rules of the referenced object.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++20 }`. Compile-time signal: 8 `static_assert` checks appear in the file. Execution signal: the translation unit defines `main`, so DejaGNU can build and run it directly when the mode is `dg-do run`.
