# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/packaged_task/cons/alloc.cc

## Purpose
This libstdc++ testsuite file targets `packaged_task` and checks its construction and assignment semantics. The file is a runtime probe, so success depends on observable synchronization, exception, or state-transition behavior rather than only template well-formedness.

## Important APIs/Data Structures
The most visible APIs and data structures are `packaged_task`, `allocator_arg`, `uneq_allocator`, `VERIFY`, `get_future`. Locally defined entry points are `f`, `test01`, `main`.

## Control Flow
Execution is organized around 3 small test function(s) and 2 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal.

## Dependencies
Direct dependencies are the headers `<future>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-options "-std=gnu++11" }`, `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `packaged_task`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
The main risk is semantic drift in libstdc++ thread support that still compiles but changes synchronization guarantees, state transitions, or the contract seen by portable user code.

## Test/Build Signals
DejaGNU marks this as a `run { target { c++11_only || c++14_only } }` test with target filters `{ c++11_only || c++14_only, pthread` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 2 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
