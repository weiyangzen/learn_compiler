# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/condition_variable_any/stop_token/wait_on.cc

## Purpose
This libstdc++ testsuite file targets `condition_variable_any` and checks its stop-token integration. The file is a runtime probe, so success depends on observable synchronization, exception, or state-transition behavior rather than only template well-formedness.

## Important APIs/Data Structures
The most visible APIs and data structures are `literals`, `mutex`, `condition_variable_any`, `stop_source`, `thread`, `unique_lock`, `this_thread`, `chrono`, and 5 more symbols. Locally defined entry points are `test_wait_stop`, `test_wait_until`, `test_wait_for`, `main`.

## Control Flow
Execution is organized around 4 small test function(s) and 11 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal. Where threads are spawned, the file typically uses a producer/consumer or waiter/controller split so that one execution lane blocks while another lane triggers notification, stop, cancellation, or result readiness.

## Dependencies
Direct dependencies are the headers `<condition_variable>`, `<thread>`, `<mutex>`, `<chrono>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-add-options libatomic }`, `// { dg-additional-options "-pthread" { target pthread } }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `condition_variable_any`. These synchronization tests sit at the boundary between libstdc++ abstractions and the host thread runtime, so they protect timing, locking, wakeup, and stop-request semantics used widely by higher-level code.

## Risks
The main risk is semantic drift in libstdc++ thread support that still compiles but changes synchronization guarantees, state transitions, or the contract seen by portable user code.

## Test/Build Signals
DejaGNU marks this as a `run { target c++20 }` test with target filters `c++20, pthread` and 3 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 11 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
