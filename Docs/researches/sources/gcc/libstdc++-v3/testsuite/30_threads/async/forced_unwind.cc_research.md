# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/async/forced_unwind.cc

## Purpose
This testcase exercises `std::async`/future integration, focusing on launch, waiting, argument forwarding, or regression-specific behavior. It is a runtime test, so thread coordination or `VERIFY` checks provide the observable pass/fail signal. One of the explicit checks is `e.code() == std::future_errc::broken_promise`.

## Important APIs/Data Structures
Headers under test: `<future>`, `<stdexcept>`, `<pthread.h>`, `<testsuite_hooks.h>`. Key library types/specializations: `std::launch::async`. Notable APIs exercised: `get`, `async`.

## Control Flow
`main` is the runtime entry point and dispatches helper routines in source order: `f`. Runtime validation uses `VERIFY` to check `e.code() == std::future_errc::broken_promise`.

## Dependencies
Included headers: `<future>`, `<stdexcept>`, `<pthread.h>`, `<testsuite_hooks.h>`. DejaGNU directives: `dg-do run { target *-*-linux* *-*-gnu* }`, `dg-options "-pthread"`, `dg-require-effective-target c++11`, `dg-require-effective-target pthread`, `dg-require-gthreads ""`, `dg-xfail-run-if "cannot catch forced_unwind" { *-*-* } { "-fno-rtti" }`. `testsuite_hooks.h` provides the `VERIFY` assertion macro used by runtime tests. Threaded tests depend on gthreads/pthread support being available for the target configuration.

## Integration Points
The testcase plugs into libstdc++ threading coverage, so it exercises both library API semantics and the underlying target thread backend. It integrates futures, launch policy handling, and background execution, which means regressions can surface across multiple library subsystems at once.

## Risks
Runtime coverage can still be scheduler-sensitive, especially when the scenario relies on threads, timeouts, or notification order. Async regressions can be intermittent on overloaded builders because readiness and timeout observations depend on both library logic and host scheduling.

## Test/Build Signals
Directive summary: `dg-do run { target *-*-linux* *-*-gnu* }`, `dg-options "-pthread"`, `dg-require-effective-target c++11`, `dg-require-effective-target pthread`, `dg-require-gthreads ""`, `dg-xfail-run-if "cannot catch forced_unwind" { *-*-* } { "-fno-rtti" }`. Runtime signal: 1 `VERIFY` checks appear in the file. Execution signal: the translation unit defines `main`, so DejaGNU can build and run it directly when the mode is `dg-do run`.
