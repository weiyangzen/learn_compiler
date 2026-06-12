# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/promise/members/at_thread_exit2.cc

## Purpose
This libstdc++ testsuite file targets `promise` and checks its member-function behavior. Source comments describe the intent as: Test set_value_at_thread_exit error conditions.

## Important APIs/Data Structures
The most visible APIs and data structures are `promise`, `future_error`, `future_errc`, `make_exception_ptr`, `move`, `VERIFY`, `set_value`, `set_value_at_thread_exit`, and 1 more symbols. Locally defined entry points are `test01`, `test02`, `test03`, `main`.

## Control Flow
Execution is organized around 4 small test function(s) and 24 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal. The file contains 12 explicit exception-handling region(s), so the negative runtime path is part of the intended behavior rather than incidental error handling.

## Dependencies
Direct dependencies are the headers `<future>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-effective-target c++11 }`, `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `promise`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
These behavioral probes can become flaky if scheduler timing, clock granularity, or backend wakeup semantics change, especially around timeout thresholds and polling loops.

## Test/Build Signals
DejaGNU marks this as a `run` test with target filters `pthread` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 24 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
