# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/simplify-boolean-expr-members.cpp

## Purpose
This is a clang-tidy lit test for readability-simplify-boolean-expr simplification of redundant boolean literals, boolean branches, negations, conditional returns, and assignments. It uses focused source snippets to assert diagnostics and fix-it output for class member expressions, integer literal suffixes.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-simplify-boolean-expr`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include A, S.

Concrete entities observed in this file:
- Types/enums: A, S.
- Functions/declarations: operator_equals, operator_or, operator_and, ternary_operator, operator_not_equal, simple_conditional_assignment_statements, complex_conditional_assignment_statements, chained_conditional_assignment, non_null_pointer_condition, null_pointer_condition, negated_non_null_pointer_condition, negated_null_pointer_condition.
- Top-level/local notable variables: m, m_b1, m_b2, m_b3, m_b4, m_i, i, bb, c2, j.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as operator_equals, operator_or, operator_and, ternary_operator, operator_not_equal, simple_conditional_assignment_statements, complex_conditional_assignment_statements, chained_conditional_assignment; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-simplify-boolean-expr %t`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-simplify-boolean-expr`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around class member expressions, integer literal suffixes, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 356 line(s), 1 `RUN:` command(s), 66 FileCheck-style directive(s), 35 fix-it expectation marker(s), and 31 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `class A {`
- `public:`
- `int m;`
