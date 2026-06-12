# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/move_iterator/greedy_ops.cc

## Purpose
This libstdc++ testsuite file targets `move_iterator` and exercises its move_iterator adapter behavior. Source comments identify the focus as: it - it; // See PR libstdc++/71771.

## Important APIs/Data Structures
The most visible APIs and data structures are `move_iterator`. Locally defined entry points are `test01`.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11 }` test; entering the helper function bodies or constructing the probe objects is sufficient to validate the property under test.

## Dependencies
Direct dependencies are the headers `<iterator>`, `<testsuite_greedy_ops.h>`. Build-time gating comes from directives such as `// { dg-options "-Wno-unused-result" }`, which bind the test to a language mode, hosted/debug configuration, or expected diagnostic/output contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `move_iterator`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
The main risk is accidental semantic drift in libstdc++ iterator support that still compiles but changes category propagation, conversion rules, or observable traversal behavior.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11 }` test with target filters `c++11` and 2 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
