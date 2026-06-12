# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/limits/denorm.style/check_values.pass.cpp

## purpose
- Checks the exact enumerator values for `std::float_denorm_style`: indeterminate, absent, and present.

## important APIs/data structures
- Standard APIs used directly: `float_round_style`, `round_indeterminate`, `round_to_nearest`, `round_toward_infinity`, `round_toward_neg_infinity`, `round_toward_zero`.
- Local helper types/data structures: `two`.
- Included headers and harness files: `<limits>`, `"test_macros.h"`.

## control flow
- `main` executes the conformance scenario with 7 `static_assert` checks, 0 runtime assertions, 0 throw sites, and 0 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<limits>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: none.

## integration points
- Integrates as a language-support conformance node in the libc++ lit test tree.

## risks
- The placeholder shape catches build integration regressions but not behavioral regressions.

## test/build signals
- Expected signal is compile/run success with 7 `static_assert` checks and 0 runtime assertions.
