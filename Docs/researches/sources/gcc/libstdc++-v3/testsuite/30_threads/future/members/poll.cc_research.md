# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/future/members/poll.cc

## Purpose
This libstdc++ testsuite file targets `future` and checks its member-function behavior. Source comments describe the intent as: Polling before ready with wait_for(0s) should be almost as fast as.

## Important APIs/Data Structures
The most visible APIs and data structures are `VERIFY`, `wait_for`, `wait_until`, `get_future`, `set_value`, `future`. Locally defined entry points are `print`, `calibrate`, `main`.

## Control Flow
Execution is organized around 3 small test function(s) and 5 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal.

## Dependencies
Direct dependencies are the headers `<future>`, `<chrono>`, `<iostream>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-options "-O3" }`, `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-gthreads "" }`, `// { dg-skip-if "no high resolution timer support" { hppa*-*-linux* } }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `future`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
These behavioral probes can become flaky if scheduler timing, clock granularity, or backend wakeup semantics change, especially around timeout thresholds and polling loops.

## Test/Build Signals
DejaGNU marks this as a `run { target c++11 }` test with target filters `c++11, pthread` and 5 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 5 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
