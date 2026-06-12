# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/rand/priority_queue/rand_regression_test.hpp

## Purpose
Acts as the top-level random-regression driver for PBDS priority queues, handling default parameters, validation, typelist dispatch, and reproducible failure reporting.

## Important APIs/Data Structures
- `detail::rand_reg_test` stores seed, iteration counts, operation probabilities for insert/modify/erase/clear/compare, and the display flag.
- `rand_regression_test<TL>` is the main templated driver function returning an integer status code.
- `usage` and `verify_params` define the CLI-style contract for the driver.

## Control Flow
- The driver initializes defaults, including a time-derived seed and probabilities for insert, modify, erase, clear, and comparison.
- `verify_params` ensures each probability is valid and that their sum does not exceed one.
- The validated `rand_reg_test` is applied across the supplied typelist with `__gnu_cxx::typelist::apply`.
- If a container test throws, the seed is printed and the exception is rethrown to preserve debugging context.
- When display is enabled, the constructor emits XML metadata tags.

## Dependencies
- `regression/common_type.hpp` for the available priority-queue typelists.
- `container_rand_regression_test.h` for the per-container harness.
- `io/verified_cmd_line_input.hpp` for input validation helpers.

## Integration Points
- Intended to back standalone tests that select a priority-queue typelist and call this function.
- Enforces `PB_DS_REGRESSION` at compile time.
- Shares the same XML metadata formatter as the associative random-regression driver.

## Risks
- As with the associative driver, the stored `m_m` field is not visibly used when constructing the container harness, which may indicate a parameter-plumbing issue.
- The default comparison probability is `1`, so random runs compare against the native model aggressively and may be expensive.
- Failure handling depends on exception propagation; callers must not swallow exceptions silently if they want reproducible diagnostics.

## Test/Build Signals
- Returns `-1` for invalid input and `-2` for unexpected validation failures before running any tests.
- Prints the failing seed on exceptions to support deterministic reruns.
- Successful execution is mainly observed through lack of exceptions and optional XML/progress output.
