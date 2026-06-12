# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/static-accessed-through-instance-nesting-threshold.cpp

## Purpose
This is a clang-tidy lit test for readability-static-accessed-through-instance rewriting of static member access through instances into qualified access. It uses focused source snippets to assert diagnostics and fix-it output for check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-static-accessed-through-instance`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include V, T, U.

Concrete entities observed in this file:
- Types/enums: V, T, U.
- Functions/declarations: f.
- Top-level/local notable variables: v, t, u.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as f; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-static-accessed-through-instance %t -- -config="{CheckOptions: {readability-static-accessed-through-instance.NameSpecifierNestingThreshold: 4}}" --`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-static-accessed-through-instance`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 33 line(s), 1 `RUN:` command(s), 6 FileCheck-style directive(s), 3 fix-it expectation marker(s), and 3 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `// Nested specifiers`
- `namespace M {`
- `namespace N {`
