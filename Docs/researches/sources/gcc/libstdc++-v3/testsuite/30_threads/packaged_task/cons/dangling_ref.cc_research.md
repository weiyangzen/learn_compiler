# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/packaged_task/cons/dangling_ref.cc

## Purpose
This libstdc++ testsuite file targets `packaged_task` and checks its construction and assignment semantics. Source comments describe the intent as: Mandates: is_invocable_r_v<R, F&, ArgTypes...> is true..

## Important APIs/Data Structures
The most visible APIs and data structures are `packaged_task`, `is_invocable_r`.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11 }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test. Expected diagnostics are embedded with `dg-error`, so continued failure with the right message family is part of the test contract.

## Dependencies
Direct dependencies are the headers `<future>`. Build-time gating comes from directives such as `// { dg-additional-options "-Wsystem-headers" }`, `// { dg-error "dangling reference" "" { target { c++14_down } } 0 }`, `// { dg-error "reference to temporary" "" { target { c++14_down } } 0 }`, `// { dg-error "static assertion failed" "" { target c++17 } 0 }`, `// { dg-error "note: .*std::is_invocable_r" "" { target c++17 } 0 }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `packaged_task`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
Negative compile tests are sensitive to diagnostic drift: unrelated template errors can accidentally satisfy DejaGNU, while message wording changes can break a valid implementation.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11 }` test with target filters `c++11, { c++14_down, c++17` and 6 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), and embedded diagnostic expectations. Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
