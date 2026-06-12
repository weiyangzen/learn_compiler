# Research: sources/gcc/libstdc++-v3/testsuite/util/statistic/sample_mean_confidence_checker.hpp

## Purpose
Implements the stopping heuristic for benchmark sampling by checking whether the sample mean appears accurate within a relative interval at approximately 95% confidence.

## Important APIs/Data Structures
- `sample_mean_confidence_checker(Value_Type sm, Value_Type sv, std::size_t num_samples, double relative_interval)`.
- Uses a hardcoded minimum sample count of 30 and a z-value of `1.976`.

## Control Flow
- Returns `false` immediately if fewer than 30 samples are available.
- Otherwise compares `sv / sqrt(num_samples)` against `relative_interval * sm / z`.
- Returns true when the estimated uncertainty is small enough.

## Dependencies
- `<math.h>`.
- `<list>` and `<numeric>` are included but unused here.

## Integration Points
- Called by `result_recorder` after each added sample.
- Encodes the statistical termination policy for the PBDS timing framework.

## Risks
- Assumes approximately normal behavior via the 30-sample threshold; skewed or heavy-tailed measurements may violate that assumption.
- Uses the sample standard deviation `sv` directly, so callers must supply the expected statistic.
- If `sm` is near zero or negative, the relative-interval comparison may behave poorly.

## Test/Build Signals
- Header-only policy helper.
- Its effectiveness is observed through whether timing loops converge in a reasonable number of samples.
