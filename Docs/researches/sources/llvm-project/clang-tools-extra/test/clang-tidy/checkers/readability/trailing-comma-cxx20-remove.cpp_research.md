# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/trailing-comma-cxx20-remove.cpp

## Purpose
This is a clang-tidy lit test for readability-trailing-comma enforcement or removal of trailing commas in enums and initializer lists. It uses focused source snippets to assert diagnostics and fix-it output for C++20 language mode, check option behavior, comma removal policy.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-trailing-comma`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include S, N, WithArray.

Concrete entities observed in this file:
- Types/enums: S, N, WithArray.
- Functions/declarations: f, nested, with_array.
- Top-level/local notable variables: a, values, count.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as f, nested, with_array; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy -std=c++20-or-later %s readability-trailing-comma %t --`
- `-config='{CheckOptions: {readability-trailing-comma.SingleLineCommaPolicy: Remove, readability-trailing-comma.MultiLineCommaPolicy: Remove}}'`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-trailing-comma`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around C++20 language mode, check option behavior, comma removal policy, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 64 line(s), 2 `RUN:` command(s), 17 FileCheck-style directive(s), 10 fix-it expectation marker(s), and 7 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `struct S { int x, y; };`
- `void f() {`
- `S s1 = {`
