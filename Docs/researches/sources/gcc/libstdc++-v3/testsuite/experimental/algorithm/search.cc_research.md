# Research: sources/gcc/libstdc++-v3/testsuite/experimental/algorithm/search.cc

## Purpose
- Regression-style runtime test for the Searcher API overload that accepts a callable searcher object, specifically proving it works with a move-only functor.

## Important APIs/Data Structures
- Experimental algorithm APIs: search
- Local helper type: move-only `nocopy` searcher object used to probe callable overload constraints
- Test functions: test01, main

## Control Flow
- `main` drives the scenario by calling test01 in sequence.
- Runtime validation is assertion-driven, with 1 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/algorithm>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }
- Support code dependency: iterator-wrapper tests rely on `testsuite_iterators.h` and assertion helpers from `testsuite_hooks.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test couples experimental algorithm headers with testsuite iterator adapters to verify interfaces before they graduate into the standard library proper.

## Risks


## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }
- Runtime assertion density: 1 `VERIFY` checks.
