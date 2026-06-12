# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/call_once/call_once1.cc

## Purpose
This testcase exercises `std::call_once` and `std::once_flag`, usually around single-execution guarantees or regression fixes. It is a runtime test, so thread coordination or `VERIFY` checks provide the observable pass/fail signal. One of the explicit checks is `false`.

## Important APIs/Data Structures
Headers under test: `<mutex>`, `<system_error>`, `<testsuite_hooks.h>`. Key library types/specializations: `std::once_flag`. Notable APIs exercised: `call_once`.

## Control Flow
`main` is the runtime entry point and dispatches helper routines in source order: `add_to_value`. Runtime validation uses `VERIFY` to check `false` and `false`.

## Dependencies
Included headers: `<mutex>`, `<system_error>`, `<testsuite_hooks.h>`. DejaGNU directives: `dg-do run { target c++11 }`, `dg-additional-options "-pthread" { target pthread }`. `testsuite_hooks.h` provides the `VERIFY` assertion macro used by runtime tests. Threaded tests depend on gthreads/pthread support being available for the target configuration.

## Integration Points
The testcase plugs into libstdc++ threading coverage, so it exercises both library API semantics and the underlying target thread backend.

## Risks
Runtime coverage can still be scheduler-sensitive, especially when the scenario relies on threads, timeouts, or notification order.

## Test/Build Signals
Directive summary: `dg-do run { target c++11 }`, `dg-additional-options "-pthread" { target pthread }`. Runtime signal: 3 `VERIFY` checks appear in the file. Execution signal: the translation unit defines `main`, so DejaGNU can build and run it directly when the mode is `dg-do run`.
