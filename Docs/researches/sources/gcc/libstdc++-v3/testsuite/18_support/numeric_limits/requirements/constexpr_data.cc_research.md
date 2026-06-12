# Research: sources/gcc/libstdc++-v3/testsuite/18_support/numeric_limits/requirements/constexpr_data.cc

## Purpose
Exercises `std::numeric_limits` in a `compile (target c++11` libstdc++ testsuite case. Expected warnings are part of the observable contract, not incidental output.

## Important APIs/Data Structures
- Local types used to shape the test: `constexpr_member_data`, `_Concept`.

## Control Flow
- `main()` contains the whole test body, so success means translation plus clean process exit.
- Diagnostic flow also matters because the test is preserving expected warning behavior.

## Dependencies
- Direct includes: `limits`, `testsuite_common_types.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- The library surface under test is `std::numeric_limits`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::numeric_limits`.

## Risks
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.
- Numeric trait expectations can shift with backend type model changes, feature macro gating, or target-specific constant definitions.

## Test/Build Signals
- Primary harness action: `compile (target c++11`.
- Relevant DejaGNU directives: `dg-do compile { target c++11`, `dg-warning "float_denorm_style' is deprecated" "" { target c++23`, `dg-warning "has_denorm' is deprecated" "" { target c++23`, `dg-warning "has_denorm_loss' is deprecated" "" { target c++23`.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
