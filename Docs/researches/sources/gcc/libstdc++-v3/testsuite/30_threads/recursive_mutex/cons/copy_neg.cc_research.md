# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/recursive_mutex/cons/copy_neg.cc

## Purpose
This libstdc++ testsuite file targets `recursive_mutex` and checks its construction and assignment semantics. The purpose is to preserve a required compile-time failure mode and make sure the implementation rejects unsupported usage for the documented reason.

## Important APIs/Data Structures
The most visible APIs and data structures are `recursive_mutex`. Locally defined entry points are `test01`. Type aliases and typedef probes such as `std::recursive_mutex` are part of the API surface being validated.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11 }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test. Expected diagnostics are embedded with `dg-error`, so continued failure with the right message family is part of the test contract.

## Dependencies
Direct dependencies are the headers `<mutex>`. Build-time gating comes from directives such as `// { dg-require-gthreads "" }`, `mutex_type m2(m1); // { dg-error "deleted" }`, `// { dg-prune-output "include" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `recursive_mutex`. These synchronization tests sit at the boundary between libstdc++ abstractions and the host thread runtime, so they protect timing, locking, wakeup, and stop-request semantics used widely by higher-level code.

## Risks
Negative compile tests are sensitive to diagnostic drift: unrelated template errors can accidentally satisfy DejaGNU, while message wording changes can break a valid implementation.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11 }` test with target filters `c++11` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), and embedded diagnostic expectations, with output pruning to keep only the relevant diagnostic. Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
