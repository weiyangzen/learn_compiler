# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/simplify-boolean-expr-c23.c

## Purpose
This is a clang-tidy lit test for readability-simplify-boolean-expr simplification of redundant boolean literals, boolean branches, negations, conditional returns, and assignments. It uses focused source snippets to assert diagnostics and fix-it output for C23 language mode.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-simplify-boolean-expr`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Macros: HAS_XYZ_FEATURE, M1, M2, SOMETHING_WICKED.
- Functions/declarations: if_with_bool_literal_condition, if_with_negated_bool_condition, operator_equals, operator_or, operator_and, ternary_operator, operator_not_equal, nested_booleans, macros, conditional_return_statements, conditional_return_statements_no_fix_1, conditional_return_statements_no_fix_2.
- Top-level/local notable variables: a1, i, b1, b2, b3, b4, b5, b6, b7, b8.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as if_with_bool_literal_condition, if_with_negated_bool_condition, operator_equals, operator_or, operator_and, ternary_operator, operator_not_equal, nested_booleans; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy -std=c23-or-later %s readability-simplify-boolean-expr %t`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include HAS_XYZ_FEATURE, M1, M2, SOMETHING_WICKED.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-simplify-boolean-expr`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around C23 language mode, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 792 line(s), 1 `RUN:` command(s), 159 FileCheck-style directive(s), 96 fix-it expectation marker(s), and 60 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `bool a1 = false;`
- `void if_with_bool_literal_condition() {`
- `int i = 0;`
