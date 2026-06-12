# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/suspicious-call-argument-option.cpp

## Purpose
This is a clang-tidy lit test for readability-suspicious-call-argument detection of likely argument-order mistakes from parameter and argument names. It uses focused source snippets to assert diagnostics and fix-it output for check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-suspicious-call-argument`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Functions/declarations: f, takeTwoParams, testMinimumIdentifierNameLength.
- Top-level/local notable variables: frobble2.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as f, takeTwoParams, testMinimumIdentifierNameLength; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-suspicious-call-argument %t`
- `-config="{CheckOptions: {readability-suspicious-call-argument.Abbreviations: 'crash='}}" -- -std=c++11-or-later`
- `%check_clang_tidy %s readability-suspicious-call-argument %t -check-suffix=MINLEN`
- `-config='{CheckOptions: {readability-suspicious-call-argument.MinimumIdentifierNameLength: 10}}' -- -std=c++11-or-later`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-suspicious-call-argument`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 16 line(s), 4 `RUN:` command(s), 2 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 2 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `void f() {}`
- `// CHECK-MESSAGES: warning: Invalid abbreviation configuration 'crash=', ignoring.`
- `void takeTwoParams(int frobble1, int frobble2);`
