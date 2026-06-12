# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/async/async.cc

## Purpose
This testcase exercises `std::async`/future integration, focusing on launch, waiting, argument forwarding, or regression-specific behavior. It is a runtime test, so thread coordination or `VERIFY` checks provide the observable pass/fail signal. One of the explicit checks is `status == std::future_status::timeout`.

## Important APIs/Data Structures
Headers under test: `<iostream>`, `<future>`, `<thread>`, `<testsuite_hooks.h>`. Local helper types: `steady_clock_copy`, `slow_clock`, `float_steady_clock`. Notable APIs exercised: `wait`, `wait_for`, `wait_until`, `get`, `async`.

## Control Flow
`main` is the runtime entry point and dispatches helper routines in source order: `work`, `test01`, `test02`, `now`, `test03`, `test04`, `test_pr91486_wait_for`, `test_pr91486_wait_until`. Runtime validation uses `VERIFY` to check `status == std::future_status::timeout` and `status == std::future_status::timeout`. Blocking waits are part of the path, so the test is sensitive to missed notifications, incorrect wake predicates, or timeout conversion bugs.

## Dependencies
Included headers: `<iostream>`, `<future>`, `<thread>`, `<testsuite_hooks.h>`. DejaGNU directives: `dg-do run`, `dg-additional-options "-pthread" { target pthread }`, `dg-require-effective-target c++11`, `dg-require-gthreads ""`. `testsuite_hooks.h` provides the `VERIFY` assertion macro used by runtime tests. Threaded tests depend on gthreads/pthread support being available for the target configuration.

## Integration Points
The testcase plugs into libstdc++ threading coverage, so it exercises both library API semantics and the underlying target thread backend. It integrates futures, launch policy handling, and background execution, which means regressions can surface across multiple library subsystems at once.

## Risks
Runtime coverage can still be scheduler-sensitive, especially when the scenario relies on threads, timeouts, or notification order. Wait/notify cases are especially exposed to lost wakeups, spurious wakeups, and backend-specific timeout conversion bugs. Async regressions can be intermittent on overloaded builders because readiness and timeout observations depend on both library logic and host scheduling.

## Test/Build Signals
Directive summary: `dg-do run`, `dg-additional-options "-pthread" { target pthread }`, `dg-require-effective-target c++11`, `dg-require-gthreads ""`. Runtime signal: 8 `VERIFY` checks appear in the file. Execution signal: the translation unit defines `main`, so DejaGNU can build and run it directly when the mode is `dg-do run`.
