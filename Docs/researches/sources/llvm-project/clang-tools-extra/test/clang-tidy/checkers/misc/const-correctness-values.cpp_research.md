# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/const-correctness-values.cpp

## Purpose
This regression test validates misc-const-correctness diagnostics and optional fixes for values, parameters, pointers, templates, transforms, configuration, and language-mode boundaries.

## Important APIs/Data Structures
- Checker under test: `misc-const-correctness`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `foo`, `variables`, `gh127776_false_positive`, `gh132931_false_positive`.
- Types modeled: `ConstNonConstClass`, `OperatorsAsConstAsPossible`, `NonConstOperators`, `MyVector`, `Value`, `ModifyingConversion`, `NonModifyingConversion`, `Tp`, `integral_constant`, `is_integral`, `not_integral`, `enable_if`.
- Callable declarations/examples include: `lambdas`, `some_function`, `nested_scopes`, `ignore_reference_to_pointers`, `some_lambda_environment_capture_all_by_reference`, `some_lambda_environment_capture_all_by_value`, `function_inout_pointer`, `function_in_pointer`, `some_pointer_taking`, `function_inout_ref`, `function_in_ref`, `some_reference_taking`.
- Expected diagnostics are encoded with 65 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 67 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: [[@LINE-1]]:3: warning: variable 'p_local0' of type 'int' can be declared 'const'`
- `CHECK-FIXES: int const p_local0 = 2;`
- `CHECK-MESSAGES: [[@LINE-1]]:3: warning: variable 'p_local0' of type 'int' can be declared 'const'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The checker tracks variable or parameter uses through assignments, calls, casts, and template contexts before deciding whether adding const is valid.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-config`, `-fno-delayed-template-parsing`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `misc-const-correctness`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s misc-const-correctness %t -- \` `-config="{CheckOptions: {\` plus 6 more `RUN` line(s).
- FileCheck signal includes 65 diagnostic marker(s), 67 fix marker(s).
- Local size signal: 1018 source line(s).
