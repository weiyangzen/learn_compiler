# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/negative_binomial_distribution/requirements/typedefs.cc

## Purpose
- This compile-time test verifies that `std::negative_binomial_distribution` exposes the nested typedefs required by the standard random facility interfaces. It is an interface-shape check rather than a behavioral test.

## Important APIs/Data Structures
- `std::negative_binomial_distribution` is the primary type under test.
- Nested standard types referenced: `param_type`, `result_type`.

## Control Flow
- The test logic is organized into `test01`.
- Most of the coverage comes from successful compilation of the declared objects and constructor or operator calls.

## Dependencies
- Headers: `<random>`.
- DejaGNU directives shape execution: `{ dg-do compile { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.4.8.2.4 Class template negative_binomial_distribution [rand.dist.bern.negbin]`; `26.4.2.4 Concept RandomNumberDistribution [rand.concept.dist]`.

## Risks
- Interface-shape tests are compile-time focused, so they will not expose runtime behavioral regressions.

## Test/Build Signals
- primary mode: `compile`, language target: `C++11`.
- Notable build constraints: `{ dg-require-cstdint "" }`.
