# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/string-compare-custom-string-classes.cpp

## Purpose
This is a clang-tidy lit test for readability-string-compare replacement of verbose compare-result comparisons with direct string relational operators. It uses focused source snippets to assert diagnostics and fix-it output for configured custom string-like classes, check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-string-compare`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include CustomStringNonTemplateBase, CustomStringTemplateBase, CustomString1, CustomString2.

Concrete entities observed in this file:
- Includes: <string>.
- Types/enums: CustomStringNonTemplateBase, CustomStringTemplateBase, CustomString1, CustomString2.
- Functions/declarations: CustomStringClasses, sv1, sv2.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as CustomStringClasses, sv1, sv2; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-string-compare %t -- -config='{CheckOptions: {readability-string-compare.StringLikeClasses: "CustomStringTemplateBase;CustomStringNonTemplateBase"}}'`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are <string>; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-string-compare`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around configured custom string-like classes, check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 35 line(s), 1 `RUN:` command(s), 2 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 2 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `#include <string>`
- `struct CustomStringNonTemplateBase {`
- `int compare(const CustomStringNonTemplateBase& Other) const {`
