# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/time/timing_test_base.hpp

## Purpose
Provides the adaptive timing core used by PBDS performance benchmarks to choose a sufficient repetition count and to average repeated samples until a confidence heuristic is satisfied.

## Important APIs/Data Structures
- `detail::timing_test_base` exposes a protected template `operator()(Functor&)` used by concrete tests.
- `get_min_resolution(Functor&)` grows the repetition count until the elapsed time exceeds `min_time_res()`.
- `run_at_resolution(Functor&, std::size_t)` times one execution with the given repetition count.
- `result_recorder<double>` aggregates samples and applies the convergence rule.

## Control Flow
- The public timing path first computes a minimum resolution by repeated doubling-plus-one growth.
- It then repeatedly runs the functor at that fixed resolution and feeds each result into `result_recorder<double>`.
- Sampling stops only when `result_recorder::add_result` returns true.
- The final reported result is the sample mean divided by the chosen resolution.

## Dependencies
- `performance/time/elapsed_timer.hpp` for the timing primitive.
- `statistic/result_recorder.hpp` for convergence logic and statistical aggregation.

## Integration Points
- Most performance test headers in this subset privately inherit from `timing_test_base`.
- The design assumes the passed functor accepts `std::size_t resolution` and internally repeats work that many times.
- `min_time_res()` acts as the shared noise-floor policy for all derived timing tests.

## Risks
- The convergence heuristic is only as good as `result_recorder`; noisy workloads can still produce unstable numbers.
- `min_time_res()` is a hardcoded constant (`1e-7`), so portability depends on `clock()` resolution and platform timing behavior.
- The approach measures repeated batches, which can hide warm-cache or allocator-state effects across repetitions.

## Test/Build Signals
- Header-only template utility with no direct test entry point.
- Successful operation depends on `elapsed_timer` and the statistical helpers being linked and numerically sensible.
- The framework uses compile-time polymorphism; API mismatches surface as template instantiation errors in derived benchmarks.
