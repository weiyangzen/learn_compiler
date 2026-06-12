# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/move_iterator/debug_neg.cc

## Purpose
This libstdc++ testsuite file targets `move_iterator` and exercises its negative/debug failure path.

## Important APIs/Data Structures
The most visible APIs and data structures are `make_move_iterator`, `begin`. Locally defined entry points are `test01`, `main`.

## Control Flow
Control flow is intentionally minimal because this is a `run { target c++11 xfail *-*-* }` test; entering the helper function bodies or constructing the probe objects is sufficient to validate the property under test.

## Dependencies
Direct dependencies are the headers `<debug/vector>`, `<iterator>`.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `move_iterator`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
A false positive here would usually mean debug assertions or hard-error diagnostics stopped triggering, which would hide misuse of invalid iterators or unsupported overloads.

## Test/Build Signals
DejaGNU marks this as a `run { target c++11 xfail *-*-* }` test with target filters `c++11 xfail *-*-*` and 1 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
