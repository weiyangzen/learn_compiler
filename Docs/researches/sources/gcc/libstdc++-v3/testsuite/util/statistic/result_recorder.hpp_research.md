# Research: sources/gcc/libstdc++-v3/testsuite/util/statistic/result_recorder.hpp

## Purpose
Implements a small statistical recorder that accumulates benchmark samples until the estimated sample mean is considered sufficiently stable.

## Important APIs/Data Structures
- `result_recorder<Value_Type>` stores a `std::list<value_type>` of observed samples plus cached sample mean and sample variance.
- `add_result(value_type res)` appends a result, recomputes statistics, and returns whether confidence is sufficient.
- `get_sample_mean()` returns the cached mean.

## Control Flow
- Each new sample is pushed into `m_l`.
- The recorder recomputes mean via `sample_mean`, variance via `sample_variance`, then passes both to `sample_mean_confidence_checker` with a fixed relative interval of `0.1`.
- Callers typically loop until `add_result` returns true.

## Dependencies
- `sample_mean.hpp`, `sample_variance.hpp`, and `sample_mean_confidence_checker.hpp`.

## Integration Points
- Used directly by `timing_test_base` to stop repeated benchmark sampling once results appear stable enough.
- The recorder is generic over value type but currently used with `double` in this subset.

## Risks
- Recomputing statistics from the full list on each sample is simple but not incremental and scales linearly with sample count.
- The fixed 10% interval and embedded confidence rule encode a policy choice that may not fit all benchmarks.

## Test/Build Signals
- Header-only generic utility.
- Higher-level timing tests provide the practical validation by relying on its stop condition.
