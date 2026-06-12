# Research: sources/gcc/libstdc++-v3/testsuite/19_diagnostics/error_category/cons/copy_neg.cc

## Purpose
Exercises `std::error_category` in a `compile (target c++11` libstdc++ testsuite case. The test is intentionally negative and passes only when the compiler rejects the annotated misuse.

## Important APIs/Data Structures
- The file is deliberately small and encodes its contract mostly through inclusion, declarations, and whether the translation unit is accepted by the harness.

## Control Flow
- `main()` contains the whole test body, so success means translation plus clean process exit.
- For negative cases, the intended end state is a compiler diagnostic at the annotated expressions or declarations.

## Dependencies
- Direct includes: `system_error`, `testsuite_error.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- The library surface under test is `std::error_category`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::error_category`.
- Integration with `testsuite_error.h` lets the file validate standard error machinery against reusable fake categories and conditions shared across diagnostics tests.

## Risks
- Negative tests are tied to specific rejection sites, so front-end diagnostic wording or overload-resolution notes can require maintenance even when semantics are unchanged.
- These diagnostics tests freeze subtle conversion, comparison, hashing, and ADL rules that are easy to regress with seemingly harmless implementation refactors.

## Test/Build Signals
- Primary harness action: `compile (target c++11`.
- Relevant DejaGNU directives: `dg-do compile { target c++11`, `dg-error "deleted"`, `dg-prune-output "testsuite_error"`, `dg-prune-output "include"`.
- Expected-failure cases rely on `dg-error` markers to prove the compiler rejects the intended misuse.
