# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/promise/members/at_thread_exit.cc

## Purpose
This libstdc++ testsuite file targets `promise` and checks its member-function behavior. The file is a runtime probe, so success depends on observable synchronization, exception, or state-transition behavior rather than only template well-formedness.

## Important APIs/Data Structures
The most visible APIs and data structures are `future`, `chrono`, `future_status`, `promise`, `thread`, `VERIFY`, `wait_for`, `get_future`, and 1 more symbols. Locally defined entry points are `Obj`, `ready`, `test01`, `main`. Helper types include `Obj`, typically small clocks, RAII wrappers, or probe objects used to trigger a particular library path.

## Control Flow
Execution is organized around 4 small test function(s) and 3 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal. Where threads are spawned, the file typically uses a producer/consumer or waiter/controller split so that one execution lane blocks while another lane triggers notification, stop, cancellation, or result readiness.

## Dependencies
Direct dependencies are the headers `<future>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-effective-target c++11 }`, `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `promise`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
These behavioral probes can become flaky if scheduler timing, clock granularity, or backend wakeup semantics change, especially around timeout thresholds and polling loops.

## Test/Build Signals
DejaGNU marks this as a `run` test with target filters `pthread` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 3 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
