# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/headers/iterator/synopsis_c++11.cc

## Purpose
This libstdc++ testsuite file targets `iterator` and exercises its header synopsis surface.

## Important APIs/Data Structures
The most visible APIs and data structures are `advance`, `distance`, `next`, `prev`, `back_insert_iterator`, `front_insert_iterator`, and 6 more named symbols. Helper types include `InputIterator`, `Distance`, `ForwardIterator`, `BidirectionalIterator`, `Iterator`, `reverse_iterator`, `Iterator1`, `Iterator2`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11_only }` test; entering the helper function bodies or constructing the probe objects is sufficient to validate the property under test.

## Dependencies
Direct dependencies are the headers `<iterator>`. Build-time gating comes from directives such as `// { dg-options "-std=gnu++11" }`, `// { dg-require-normal-namespace "" }`, which bind the test to a language mode, hosted/debug configuration, or expected diagnostic/output contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `iterator`. Instead of exercising a runtime algorithm, it cross-checks the public `<iterator>` synopsis against the implementation namespace, so it guards exported declarations and feature availability.

## Risks
The main risk is accidental semantic drift in libstdc++ iterator support that still compiles but changes category propagation, conversion rules, or observable traversal behavior.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11_only }` test with target filters `c++11_only` and 3 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
