# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/promise/cons/move.cc

## Purpose
This libstdc++ testsuite file targets `promise` and checks its construction and assignment semantics. The file is a runtime probe, so success depends on observable synchronization, exception, or state-transition behavior rather than only template well-formedness.

## Important APIs/Data Structures
The most visible APIs and data structures are `move`, `future_error`, `VERIFY`, `get_future`, `set_value`, `promise`. Locally defined entry points are `test01`, `main`.

## Control Flow
Execution is organized around 2 small test function(s) and 3 `VERIFY` assertion(s), with `main` dispatching the probes and using assertion failure as the observable signal. The file contains 1 explicit exception-handling region(s), so the negative runtime path is part of the intended behavior rather than incidental error handling.

## Dependencies
Direct dependencies are the headers `<future>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used to convert semantic mismatches into testsuite failures. Build-time gating comes from directives such as `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-effective-target c++11 }`, `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `promise`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
The main risk is semantic drift in libstdc++ thread support that still compiles but changes synchronization guarantees, state transitions, or the contract seen by portable user code.

## Test/Build Signals
DejaGNU marks this as a `run` test with target filters `pthread` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), 3 runtime `VERIFY` check(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
