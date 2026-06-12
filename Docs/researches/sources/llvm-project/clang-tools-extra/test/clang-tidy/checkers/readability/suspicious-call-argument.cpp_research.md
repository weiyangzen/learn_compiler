# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/suspicious-call-argument.cpp

## Purpose
This is a clang-tidy lit test for readability-suspicious-call-argument detection of likely argument-order mistakes from parameter and argument names. It uses focused source snippets to assert diagnostics and fix-it output for switch case/default statements.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-suspicious-call-argument`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include class, numbers, TestClass, DerivedTestClass, PrivateDerivedClass, DerivedOfDerivedTestClass.

Concrete entities observed in this file:
- Types/enums: class, numbers, TestClass, DerivedTestClass, PrivateDerivedClass, DerivedOfDerivedTestClass, type1, type2, type3, callable1.
- Functions/declarations: foo_1, foo_2, foo_3, foo_4, foo_5, foo_6, foo_7, foo_8, fun, fun2, value_const_reference, const_ref_value_swapped.
- Top-level/local notable variables: m, mmmmmm, nnnnnn, qqqqqq, pppppp, ffffff, eeeeee, kkkkkk, jjjjjj, iiiiii.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as foo_1, foo_2, foo_3, foo_4, foo_5, foo_6, foo_7, foo_8; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-suspicious-call-argument %t -- -- -std=c++11-or-later`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are self-contained in this file; macros involved include none of note.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-suspicious-call-argument`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around switch case/default statements, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 516 line(s), 1 `RUN:` command(s), 35 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 33 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `void foo_1(int aaaaaa, int bbbbbb) {}`
- `void foo_2(int source, int aaaaaa) {}`
- `void foo_3(int valToRet, int aaaaaa) {}`
