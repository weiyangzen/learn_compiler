# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/uniqueptr-delete-release.cpp

## Purpose
This is a clang-tidy lit test for readability-uniqueptr-delete-release replacement of delete p.release() with safer unique_ptr operations. It uses focused source snippets to assert diagnostics and fix-it output for check option behavior.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-uniqueptr-delete-release`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include NotDefaultDeleter, NotUniquePtr.

Concrete entities observed in this file:
- Includes: <memory>.
- Macros: DELETE_RELEASE.
- Types/enums: NotDefaultDeleter, NotUniquePtr.
- Functions/declarations: ReturnsAUnique, Positives, release, Negatives, NegativeDeleterT, NegativesWithTemplate.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as ReturnsAUnique, Positives, release, Negatives, NegativeDeleterT, NegativesWithTemplate; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-uniqueptr-delete-release %t -check-suffix=NULLPTR`
- `%check_clang_tidy %s readability-uniqueptr-delete-release %t -check-suffix=RESET -config='{`
- `CheckOptions: {readability-uniqueptr-delete-release.PreferResetCall: true}}'`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are <memory>; macros involved include DELETE_RELEASE.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-uniqueptr-delete-release`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around check option behavior, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 107 line(s), 3 `RUN:` command(s), 36 FileCheck-style directive(s), 18 fix-it expectation marker(s), and 18 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `#include <memory>`
- `std::unique_ptr<int>& ReturnsAUnique();`
- `void Positives() {`
