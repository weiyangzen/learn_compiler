# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/normal_distribution/cons/default.cc

## Purpose
- This run-time test checks the default-construction contract for `std::normal_distribution`. It focuses on the post-construction state that libstdc++ exposes before any user-supplied parameters or seeds are applied.

## Important APIs/Data Structures
- `std::normal_distribution` is the primary type under test.
- Nested standard types referenced: `param_type`, `result_type`.
- Key member calls exercised: `mean()`, `stddev()`, `min()`, `max()`, `lowest()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`, type-trait helpers from `testsuite_common_types.h`.

## Control Flow
- `main` delegates to `test01`, `test02` to keep the test logic isolated.
- Observed runtime assertions include: `u.mean() == 0.0`; `u.stddev() == 1.0`; `u.min() == std::numeric_limits<result_type>::lowest()`.
- Streaming operators are exercised through a `std::stringstream` round-trip path.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`, `<testsuite_common_types.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.8.5.1 Class template normal_distribution [rand.dist.norm.normal]`; `26.5.1.6 random number distribution requirements [rand.req.dist]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 4 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
