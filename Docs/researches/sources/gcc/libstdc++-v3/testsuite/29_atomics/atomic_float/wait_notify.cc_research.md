# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_float/wait_notify.cc

## Purpose
This testcase targets floating-point atomic support, including traits, initialization, compare-exchange behavior, or C++20/C++23 extensions. It is a runtime test, so thread coordination or `VERIFY` checks provide the observable pass/fail signal. One of the explicit checks is `a.load() != 0.0`.

## Important APIs/Data Structures
Headers under test: `<atomic>`, `<thread>`, `<testsuite_hooks.h>`. Key library types/specializations: `std::atomic<Tp>`, `std::thread`. Notable APIs exercised: `wait`, `notify_one`, `load`, `store`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. Runtime validation uses `VERIFY` to check `a.load() != 0.0`. The scenario includes worker-thread creation and a join path, so correctness depends on synchronization reaching quiescence without deadlock or use-after-free. Blocking waits are part of the path, so the test is sensitive to missed notifications, incorrect wake predicates, or timeout conversion bugs.

## Dependencies
Included headers: `<atomic>`, `<thread>`, `<testsuite_hooks.h>`. DejaGNU directives: `dg-do run { target c++20 }`, `dg-require-gthreads ""`, `dg-additional-options "-pthread" { target pthread }`, `dg-add-options libatomic`. `testsuite_hooks.h` provides the `VERIFY` assertion macro used by runtime tests. `libatomic` may be required on targets where the library does not inline all needed atomic primitives. Threaded tests depend on gthreads/pthread support being available for the target configuration.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Runtime coverage can still be scheduler-sensitive, especially when the scenario relies on threads, timeouts, or notification order.

## Test/Build Signals
Directive summary: `dg-do run { target c++20 }`, `dg-require-gthreads ""`, `dg-additional-options "-pthread" { target pthread }`, `dg-add-options libatomic`. Runtime signal: 1 `VERIFY` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
