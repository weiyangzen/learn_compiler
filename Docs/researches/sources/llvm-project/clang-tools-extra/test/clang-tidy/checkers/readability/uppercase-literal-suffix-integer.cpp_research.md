# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/uppercase-literal-suffix-integer.cpp

## Purpose
This is a clang-tidy lit test for readability-uppercase-literal-suffix normalization of literal suffix spelling. It uses focused source snippets to assert diagnostics and fix-it output for switch case/default statements, integer literal suffixes.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-uppercase-literal-suffix`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include a, Vector, Foo.

Concrete entities observed in this file:
- Includes: "integral_constant.h", <cstddef>.
- Macros: PASSTHROUGH, MACRO.
- Types/enums: a, Vector, Foo.
- Functions/declarations: integer_suffix, integer_complex_suffix, macros, user_defined_literals, template_test, actual_template_test, read_test, c, d, test_non_type_template_parameter.
- Top-level/local notable variables: foo, table, x, f.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as integer_suffix, integer_complex_suffix, macros, user_defined_literals, template_test, actual_template_test, read_test, c; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-uppercase-literal-suffix %t`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are "integral_constant.h", <cstddef>; macros involved include PASSTHROUGH, MACRO.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-uppercase-literal-suffix`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around switch case/default statements, integer literal suffixes, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 240 line(s), 1 `RUN:` command(s), 38 FileCheck-style directive(s), 18 fix-it expectation marker(s), and 20 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `#include "integral_constant.h"`
- `#include <cstddef>`
- `void integer_suffix() {`
