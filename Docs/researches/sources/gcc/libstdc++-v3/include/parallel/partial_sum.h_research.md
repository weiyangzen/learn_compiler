# Research: sources/gcc/libstdc++-v3/include/parallel/partial_sum.h

## Purpose
This file implements the GNU parallel-mode version of `std::partial_sum`, specifically a linear two-phase prefix-sum algorithm over random-access input.

## Important APIs/Data Structures
- `__parallel_partial_sum_basecase(...)`: sequential helper that writes prefix sums from a provided initial value.
- `__parallel_partial_sum_linear(...)`: main OpenMP implementation.
- `__parallel_partial_sum(...)`: dispatcher using `_Settings::get().partial_sum_algorithm`.
- Uses `_Settings`, `_ThreadIndex`, iterator traits, and temporary arrays `__borders` and `__sums`.

## Control Flow
1. `__parallel_partial_sum` computes `__n` and switches on the configured algorithm.
2. `__parallel_partial_sum_linear` selects a thread count capped by input length.
3. A parallel region allocates split borders and per-thread partial totals.
4. Thread 0 writes the first chunk directly; other threads compute chunk totals with parallel `accumulate`.
5. A single thread runs a prefix sum over `__sums`.
6. Each thread resumes and writes its chunk using its inherited offset.
7. Manually constructed temporaries are destroyed and buffers freed.

## Dependencies
- `<omp.h>` for team management and barriers.
- `<new>` for placement new and manual storage management.
- `parallel/numericfwd.h` for parallel `accumulate`.
- `parallel/parallel.h` for settings, tags, and types.

## Integration Points
- Intended to back overloaded parallel-mode `partial_sum` entry points elsewhere in libstdc++.
- Reads `_Settings::partial_sum_algorithm` and `_Settings::partial_sum_dilation`, so tuning is externalized.
- Relies on `__get_max_threads()` and `__equally_split()` from the broader parallel support layer.

## Risks
- Assumes associative behavior from the binary operation; non-associative operations can produce different results than strict sequential order.
- Manual lifetime management for `__sums` is error-prone if the value type throws during construction or copying.
- The code assumes random-access iteration via arithmetic like `__begin + k`.

## Test/Build Signals
- Requires OpenMP support because it includes `<omp.h>` and uses OpenMP pragmas.
- There is a single implemented algorithm branch (`LINEAR`); other enum values hit an assertion path.
- Good tests would compare small inputs, one-thread execution, uneven chunk sizes, and custom associative operators.
