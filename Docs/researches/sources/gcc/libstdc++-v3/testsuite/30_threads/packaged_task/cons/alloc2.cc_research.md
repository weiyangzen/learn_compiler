# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/packaged_task/cons/alloc2.cc

## Purpose
This libstdc++ testsuite file targets `packaged_task` and checks its construction and assignment semantics. Source comments describe the intent as: Test that packaged_task can be default-constructed or move-constructed.

## Important APIs/Data Structures
The most visible APIs and data structures are `packaged_task`, `allocator_arg`, `allocator`, `tuple`. Type aliases and typedef probes such as `packaged_task<void()>` are part of the API surface being validated.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target { c++11_only || c++14_only } }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test.

## Dependencies
Direct dependencies are the headers `<future>`, `<memory>`, `<tuple>`. Build-time gating comes from directives such as `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `packaged_task`. These files exercise the shared-state machinery that links producers, consumers, and asynchronous result transport, so a regression often crosses component boundaries instead of staying local to one class template.

## Risks
The main risk is semantic drift in libstdc++ thread support that still compiles but changes synchronization guarantees, state transitions, or the contract seen by portable user code.

## Test/Build Signals
DejaGNU marks this as a `compile { target { c++11_only || c++14_only } }` test with target filters `{ c++11_only || c++14_only` and 2 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
