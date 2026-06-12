# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/const-correctness-templates.cpp

## Purpose
This regression test validates misc-const-correctness diagnostics and optional fixes for values, parameters, pointers, templates, transforms, configuration, and language-mode boundaries.

## Important APIs/Data Structures
- Checker under test: `misc-const-correctness`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `gh57297`, `gh70323`, `gh60895`.
- Types modeled: `Stream`, `T`.
- Callable declarations/examples include: `type_dependent_variables`, `instantiate_template_cases`, `f`, `concatenate1`, `concatenate2`, `concatenate3`, `f1`, `f2`.
- Expected diagnostics are encoded with 2 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 2 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES:[[@LINE-1]]:3: warning: variable 'value_int' of type 'int' can be declared 'const'`
- `CHECK-FIXES: int const value_int = 42;`
- `CHECK-MESSAGES:[[@LINE-1]]:3: warning: variable 'x' of type 'int' can be declared 'const'`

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
- Primary `RUN` signal: `%check_clang_tidy %s misc-const-correctness %t -- \` `-config="{CheckOptions: {\` plus 5 more `RUN` line(s).
- FileCheck signal includes 2 diagnostic marker(s), 2 fix marker(s).
- Local size signal: 75 source line(s).
