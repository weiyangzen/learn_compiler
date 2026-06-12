# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/simplify-boolean-expr-demorgan.cpp

## Purpose
This is a clang-tidy lit test for readability-simplify-boolean-expr simplification of redundant boolean literals, boolean branches, negations, conditional returns, and assignments. It uses focused source snippets to assert diagnostics and fix-it output for De Morgan rewrites, check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-simplify-boolean-expr`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Functions/declarations: eat, foo.
- Top-level/local notable variables: X, Init.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as eat, foo; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-simplify-boolean-expr %t`
- `%check_clang_tidy -check-suffixes=",RELAXED" %s`
- `readability-simplify-boolean-expr %t -- -config="{CheckOptions: {`
- `readability-simplify-boolean-expr.SimplifyDeMorganRelaxed: true}}" --`
- `clang-tidy %s -checks=-*,readability-simplify-boolean-expr -config="{CheckOptions: {`
- `readability-simplify-boolean-expr.SimplifyDeMorgan: false,`
- `readability-simplify-boolean-expr.SimplifyDeMorganRelaxed: true}}"`
- `-- 2>&1 | FileCheck %s -check-prefix=CHECK-BAD-CONFIG`
- ... 1 additional `RUN:` command(s) in the file.

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-simplify-boolean-expr`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around De Morgan rewrites, check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 108 line(s), 9 `RUN:` command(s), 52 FileCheck-style directive(s), 25 fix-it expectation marker(s), and 27 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `// Check when we can convert !(A Op B) -> !A InvOp !B.`
- `// Verify warning issued when invalid options are specified.`
- `// CHECK-BAD-CONFIG: warning: readability-simplify-boolean-expr: 'SimplifyDeMorganRelaxed' cannot be enabled without 'SimplifyDeMorgan' enabled`
