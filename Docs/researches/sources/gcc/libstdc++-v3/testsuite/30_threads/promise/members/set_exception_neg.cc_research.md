# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/promise/members/set_exception_neg.cc

## Purpose
This libstdc++ testsuite file targets `promise` and checks its member-function behavior. It also acts as a regression fence for `LWG 2276. Missing requirement on std::promise::set_exception`. Source comments describe the intent as: LWG 2276. Missing requirement on std::promise::set_exception.

## Important APIs/Data Structures
The most visible APIs and data structures are `promise`, `exception_ptr`, `get_future`, `set_exception`. Locally defined entry points are `main`.

## Control Flow
Control flow is intentionally minimal because this is a `run { xfail *-*-* }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test.

## Dependencies
Direct dependencies are the headers `<future>`. Build-time gating comes from directives such as `// { dg-options "-D_GLIBCXX_ASSERTIONS" }`, `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-effective-target c++11 }`, `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `promise`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template. The path and comments tie the result back to `LWG 2276. Missing requirement on std::promise::set_exception`, making the file part of the long-term regression coverage for that defect report or standards issue.

## Risks
Negative compile tests are sensitive to diagnostic drift: unrelated template errors can accidentally satisfy DejaGNU, while message wording changes can break a valid implementation. These behavioral probes can become flaky if scheduler timing, clock granularity, or backend wakeup semantics change, especially around timeout thresholds and polling loops.

## Test/Build Signals
DejaGNU marks this as a `run { xfail *-*-* }` test with target filters `pthread` and 5 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
