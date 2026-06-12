# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/simplify-boolean-expr-macros.cpp

## Purpose
This is a clang-tidy lit test for readability-simplify-boolean-expr simplification of redundant boolean literals, boolean branches, negations, conditional returns, and assignments. It uses focused source snippets to assert diagnostics and fix-it output for De Morgan rewrites, macro expansion handling, check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-simplify-boolean-expr`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Macros: NEGATE, NOT_AND_NOT.
- Functions/declarations: without_macro, macro.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as without_macro, macro; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy -check-suffixes=,MACROS %s readability-simplify-boolean-expr %t`
- `%check_clang_tidy %s readability-simplify-boolean-expr %t`
- `-- -config="{CheckOptions: {readability-simplify-boolean-expr.IgnoreMacros: true}}"`
- `--`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include NEGATE, NOT_AND_NOT.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-simplify-boolean-expr`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around De Morgan rewrites, macro expansion handling, check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 30 line(s), 4 `RUN:` command(s), 10 FileCheck-style directive(s), 5 fix-it expectation marker(s), and 5 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `// Ignore expressions in macros.`
- `#define NEGATE(expr) !(expr)`
- `#define NOT_AND_NOT(a, b) (!a && !b)`
