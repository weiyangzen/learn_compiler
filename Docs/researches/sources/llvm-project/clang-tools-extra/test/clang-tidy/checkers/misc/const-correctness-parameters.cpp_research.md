# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/const-correctness-parameters.cpp

## Purpose
This regression test validates misc-const-correctness diagnostics and optional fixes for values, parameters, pointers, templates, transforms, configuration, and language-mode boundaries.

## Important APIs/Data Structures
- Checker under test: `misc-const-correctness`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `ns`, `std`.
- Types modeled: `Bar`, `is_bar`, `enable_if`, `true_type`, `false_type`, `bool_constant`, `TemplateClass`, `OuterTemplate`, `Container`, `Block`, `function`, `Decl`.
- Callable declarations/examples include: `const_method`, `mutating_method`, `ref_param_const`, `ref_param_already_const`, `ref_param_mutated`, `ref_param_member_modified`, `pointer_param_read_only`, `pointer_param_mutated_pointee`, `pointer_param_mutated_pointer`, `value_param_int`, `value_param_struct`, `multiple_params_mixed`.
- Expected diagnostics are encoded with 68 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 54 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-FIXES: void ref_param_const(Bar const& b);`
- `CHECK-MESSAGES: [[@LINE-1]]:22: warning: variable 'b' of type 'Bar &' can be declared 'const'`
- `CHECK-FIXES: void ref_param_const(Bar const& b) {`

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
- Primary `RUN` signal: `%check_clang_tidy %s misc-const-correctness %t -- \` `-config="{CheckOptions: {\` plus 4 more `RUN` line(s).
- FileCheck signal includes 68 diagnostic marker(s), 54 fix marker(s).
- Local size signal: 542 source line(s).
