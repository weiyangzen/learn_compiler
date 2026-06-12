# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_random.h

## Purpose
Supplies statistical sanity checks and analytical PMF helpers for `<random>` tests, plus a probe for `std::random_device` backend availability.

## Important APIs/data structures
- `testDiscreteDist<BINS, N, Distribution, Pdf>()`: histogram-based distribution validator.
- Probability helpers: `bernoulli_pdf`, `binomial_pdf`, `discrete_pdf`, `geometric_pdf`, `negative_binomial_pdf`, `poisson_pdf`, `uniform_int_pdf`, `lbincoef`, `hypergeometric_pdf`.
- `random_device_available(const std::string&) noexcept`.

## Control flow
- `testDiscreteDist` samples `N` values from a callable distribution, accumulates counts for results in `[0, BINS)`, evaluates expected probabilities via `pdf(i)`, then `VERIFY`s that deviations are within a loose significance threshold.
- Analytical PMF helpers return zero for out-of-domain inputs and otherwise compute closed-form probabilities, often gated on C99 math support.
- `random_device_available` attempts to construct `std::random_device` with a token and catches `std::system_error` to report backend absence cleanly.

## Dependencies
- `<cmath>`, `<initializer_list>`, `<system_error>`, `<random>`, and local `<testsuite_hooks.h>`.
- Some PMF helpers require `_GLIBCXX_USE_C99_MATH_FUNCS`.

## Integration points
- Used by random distribution tests to compare sampled behavior with expected discrete probabilities.
- Token probe supports platform-specific `random_device` backend tests without turning missing devices into hard failures.

## Risks
- Statistical checks are heuristic and can still produce occasional false positives or false negatives depending on RNG variance.
- `hypergeometric_pdf` appears to return a log-combination expression instead of exponentiating it; tests using it must know whether they expect log-space or probability-space values.
- Numeric stability depends on the chosen formulas and available math functions.

## Test/build signals
- Runtime helper with probabilistic assertions.
- C99 math feature gates imply some distribution tests are conditionally compiled or weakened on limited targets.
