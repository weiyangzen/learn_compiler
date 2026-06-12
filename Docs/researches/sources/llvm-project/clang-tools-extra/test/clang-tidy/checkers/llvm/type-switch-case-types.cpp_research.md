# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/type-switch-case-types.cpp

## Purpose
This regression test validates llvm-type-switch-case-types removal of redundant TypeSwitch Case template arguments when lambda parameter types already provide the case type.

## Important APIs/Data Structures
- Checker under test: `llvm-type-switch-case-types`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`, `other`.
- Types modeled: `TypeSwitch`, `Base`, `DerivedA`, `DerivedB`, `Type`, `Float16Type`, `OtherClass`.
- Macros modeled: `CASE_TYPE`, `MAKE_CASE`.
- Callable declarations/examples include: `TypeSwitch`, `test_explicit_type_matches_lambda_param`, `test_value_type_switch`, `test_auto_param_with_explicit_type`, `test_already_inferred_case`, `test_const_param`, `test_comments_preserved`, `test_whitespace`, `test_template_keyword`, `test_fully_qualified`, `test_inside_llvm_namespace`, `test_macro_in_type`.
- Expected diagnostics are encoded with 20 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 10 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:8: warning: redundant explicit template argument`
- `CHECK-FIXES: .Case([](DerivedA *a) { return 10; });`
- `CHECK-MESSAGES: :[[@LINE-1]]:8: warning: redundant explicit template argument`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-std=c++17-or-later`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-type-switch-case-types`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy -std=c++17-or-later %s llvm-type-switch-case-types %t`.
- FileCheck signal includes 20 diagnostic marker(s), 10 fix marker(s), 6 note-related marker(s).
- Local size signal: 181 source line(s).
