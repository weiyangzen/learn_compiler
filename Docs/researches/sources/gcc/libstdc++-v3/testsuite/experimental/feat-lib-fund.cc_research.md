# Research: sources/gcc/libstdc++-v3/testsuite/experimental/feat-lib-fund.cc

## Purpose
- Header-availability smoke test for the Library Fundamentals TS surface, making sure the experimental headers can all be preprocessed together.

## Important APIs/Data Structures
- Header surface under probe: <experimental/algorithm>, <experimental/any>, <experimental/array>, <experimental/chrono>, <experimental/deque>, <experimental/forward_list>, <experimental/functional>, <experimental/iterator>, <experimental/list>, <experimental/map>
- No runtime data structures exist; the preprocessor and header declarations are the contract under test

## Control Flow
- Control flow is compile-time only: including the listed headers and evaluating feature-test macro conditions is enough to pass or fail the test.

## Dependencies
- Direct includes: <experimental/algorithm>, <experimental/any>, <experimental/array>, <experimental/chrono>, <experimental/deque>, <experimental/forward_list>, <experimental/functional>, <experimental/iterator>, <experimental/list>, <experimental/map>, <experimental/memory>, <experimental/memory_resource>
- DejaGnu directives: // { dg-do preprocess }

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- These probes integrate with the feature-test macro contract documented for standard and experimental headers, catching accidental macro drift.

## Risks
- Preprocess-only probes catch declaration and macro regressions but cannot validate runtime semantics or ODR/linkage issues.

## Test/Build Signals
- Primary harness mode: `preprocess`.
- Build/target gates: // { dg-do preprocess }
