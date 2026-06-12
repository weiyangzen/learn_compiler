# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/priority_queue/timing/join_test.hpp

## Purpose
Benchmarks priority-queue `join` cost by timing queue construction alone and queue construction plus join, then subtracting the two measurements.

## Important APIs/Data Structures
- `detail::double_push_functor<It, Cntnr>` builds two queues and pushes the same range into both.
- `detail::double_push_join_functor<It, Cntnr>` does the same work and then calls `c0.join(c1)`.
- `join_test<It>` owns the input iterator anchor and range sweep parameters.

## Control Flow
- For each tested size, the driver advances an input end iterator and times `double_push_functor` and `double_push_join_functor` separately through `timing_test_base`.
- It subtracts the baseline push-only cost from the push-plus-join cost, clamps the delta to `min_time_res()`, normalizes by `v`, and records the result.
- A private helper named `join` exists but is unused in the public flow.

## Dependencies
- `timing_test_base.hpp`, `xml_formatter.hpp`, and `common_type/priority_queue/string_form.hpp`.
- `<iterator>` and PBDS type utilities.

## Integration Points
- Requires a priority queue type with `push`, `join`, default construction, and `const_reference`.
- Uses the common performance XML schema, so it integrates with the PBDS performance-report collector.
- The subtraction approach is designed to isolate `join` from queue-population overhead.

## Risks
- Differential timing can amplify noise when push time dominates and join time is small.
- Clamping to `min_time_res()` hides negative or near-zero deltas rather than exposing measurement instability.
- Because both queues receive identical values, the test only covers one join scenario and not skewed or disjoint heaps.

## Test/Build Signals
- Header-only template; build success requires a container exposing `join`.
- Runtime validation is indirect: any API mismatch is a compile error, and successful runs emit XML datapoints.
- The use of `min_time_res()` shows this file depends on the timing framework's noise floor convention.
