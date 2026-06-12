# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/rand/assoc/rand_regression_test.hpp

## Purpose
Provides the top-level entry point for randomized associative-container regression tests, including parameter validation, usage text, seed selection, and typelist dispatch.

## Important APIs/Data Structures
- `detail::rand_reg_test` stores the seed, iteration counts, operation probabilities, and display flag, and applies `container_rand_regression_test<Cntnr>` to each container type.
- `rand_regression_test<TL>` is the main templated driver returning an `int` status code.
- Helper functions `usage` and `verify_params` provide CLI-style validation support.

## Control Flow
- The driver seeds defaults for iteration count, distinct key count, random seed, and operation probabilities.
- `verify_params` checks probability values and total-operation probability consistency.
- On success, the code builds a `rand_reg_test` functor and passes it to `__gnu_cxx::typelist::apply`.
- If any container test throws, the wrapper prints the failing seed and rethrows so the run can be reproduced.
- When display is enabled, constructing `rand_reg_test` emits XML metadata through `xml_test_rand_regression_formatter`.

## Dependencies
- `container_rand_regression_test.h` for the per-container harness.
- `io/verified_cmd_line_input.hpp` for `verify_prob` and related input validation.
- `regression/common_type.hpp` and associative common-type headers for typelist definitions.

## Integration Points
- Expected to be called from small test executables that choose a typelist and forward `iter`, `keys`, and program name.
- Works with the PBDS regression macro `PB_DS_REGRESSION`, enforced at compile time.
- The status-code convention (`0`, `-1`, `-2`) is suitable for shell-driven testsuite binaries.

## Risks
- The parameter `m_m` is stored in `rand_reg_test` but the visible `operator()(Cntnr)` passes `m_n` twice to `container_rand_regression_test`, which may be intentional or a latent bug depending on the `.tcc` contract.
- Validation checks probability ranges but not semantic relationships beyond sum constraints.
- Because failures rethrow after printing the seed, higher-level drivers must still convert exceptions into test failures.

## Test/Build Signals
- Compile-time signal: `PB_DS_REGRESSION` must be defined.
- Runtime signal: XML header output appears when `disp` is true, and failure messages include the seed for reproducibility.
- The function returns negative codes for bad input before any randomized testing begins.
