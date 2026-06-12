# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/uppercase-literal-suffix-cxx23.cpp

## Purpose
This is a clang-tidy lit test for readability-uppercase-literal-suffix normalization of literal suffix spelling. It uses focused source snippets to assert diagnostics and fix-it output for C++23 language mode, switch case/default statements, floating-point literal suffixes.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-uppercase-literal-suffix`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include small test-only functions, variables, macros, and expressions.

Concrete entities observed in this file:
- Includes: "integral_constant.h", <cstddef>, <stdfloat>.
- Functions/declarations: normal_literals, hexadecimal_literals, size_t_suffix.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as normal_literals, hexadecimal_literals, size_t_suffix; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy -std=c++23-or-later %s readability-uppercase-literal-suffix %t -- -- -target aarch64-linux-gnu`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are "integral_constant.h", <cstddef>, <stdfloat>; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-uppercase-literal-suffix`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around C++23 language mode, switch case/default statements, floating-point literal suffixes, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 264 line(s), 1 `RUN:` command(s), 44 FileCheck-style directive(s), 22 fix-it expectation marker(s), and 22 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `// TODO: When Clang adds support for C++23 floating-point types, enable these tests by:`
- `//    1. Removing all the #if 0 + #endif guards.`
- `//    2. Removing all occurrences of the string "DISABLED-" in this file.`
