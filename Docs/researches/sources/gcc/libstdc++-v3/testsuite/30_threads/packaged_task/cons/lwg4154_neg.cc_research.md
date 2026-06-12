# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/packaged_task/cons/lwg4154_neg.cc

## Purpose
This libstdc++ testsuite file targets `packaged_task` and checks its construction and assignment semantics. It also acts as a regression fence for `LWG 4154. The Mandates for std::packaged_task's constructor from`. Source comments describe the intent as: LWG 4154. The Mandates for std::packaged_task's constructor from.

## Important APIs/Data Structures
The most visible APIs and data structures are `packaged_task`, `is_invocable_r_v`. Helper types include `F`, `Frv`, `Fnc`, typically small clocks, RAII wrappers, or probe objects used to trigger a particular library path.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11 }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test. Expected diagnostics are embedded with `dg-error`, so continued failure with the right message family is part of the test contract.

## Dependencies
Direct dependencies are the headers `<future>`. Build-time gating comes from directives such as `std::packaged_task<void()> p(f); // { dg-error "here" }`, `// { dg-error "static assertion failed" "" { target *-*-* } 0 }`, `// { dg-error "note: .*std::is_invocable_r_v<void, " "" { target c++17 } 0 }`, `std::packaged_task<int*()> p2(Frv{}); // { dg-error "here" }`, `// { dg-error "note: .*std::is_invocable_r_v<int., " "" { target c++17 } 0 }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `packaged_task`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template. The path and comments tie the result back to `LWG 4154. The Mandates for std::packaged_task's constructor from`, making the file part of the long-term regression coverage for that defect report or standards issue.

## Risks
Negative compile tests are sensitive to diagnostic drift: unrelated template errors can accidentally satisfy DejaGNU, while message wording changes can break a valid implementation.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11 }` test with target filters `c++11, *-*-*, c++17` and 6 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), and embedded diagnostic expectations. Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
