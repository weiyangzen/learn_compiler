# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/use-anyofallof-cpp20.cpp

## Purpose
This is a clang-tidy lit test for readability-use-anyofallof recognition of range loops that can be expressed with standard algorithms. It uses focused source snippets to assert diagnostics and fix-it output for C++20 ranges/algorithm form.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-use-anyofallof`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Includes: <vector>, <initializer_list>.
- Functions/declarations: good_any_of, good_all_of, get_dummy_vec, good_any_of_temporary_vector, good_all_of_temporary_vector, any_of_initializer_list, all_of_initializer_list, good_any_of_explicit_initializer_list, good_all_of_explicit_initializer_list.
- Top-level/local notable variables: v.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as good_any_of, good_all_of, get_dummy_vec, good_any_of_temporary_vector, good_all_of_temporary_vector, any_of_initializer_list, all_of_initializer_list, good_any_of_explicit_initializer_list; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy -std=c++20-or-later %s readability-use-anyofallof %t`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are <vector>, <initializer_list>; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-use-anyofallof`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around C++20 ranges/algorithm form, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 78 line(s), 1 `RUN:` command(s), 14 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 8 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `#include <vector>`
- `#include <initializer_list>`
- `bool good_any_of() {`
