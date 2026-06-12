# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/const-correctness-parameters-header.cpp

## Purpose
This regression test validates misc-const-correctness diagnostics and optional fixes for values, parameters, pointers, templates, transforms, configuration, and language-mode boundaries.

## Important APIs/Data Structures
- Checker under test: `misc-const-correctness`.
- Top-level execution is defined by file-local `RUN` comments.
- Includes: `"correctness.h"`.
- Callable declarations/examples include: `func_with_ref_param`, `func_mixed_params`, `multi_decl_func`.
- Expected diagnostics are encoded with 3 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 3 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE+1]]:26: warning: variable 's' of type 'S &' can be declared 'const'`
- `CHECK-FIXES: void func_with_ref_param(S const& s) {`
- `CHECK-MESSAGES: :[[@LINE+1]]:31: warning: variable 'readonly' of type 'S &' can be declared 'const'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The checker tracks variable or parameter uses through assignments, calls, casts, and template contexts before deciding whether adding const is valid.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Header dependencies are intentionally synthetic or local: `"correctness.h"`.
- Important command options: `-fno-delayed-template-parsing`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `misc-const-correctness`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `rm -rf %t` `mkdir %t` plus 4 more `RUN` line(s).
- FileCheck signal includes 3 diagnostic marker(s), 3 fix marker(s).
- Local size signal: 27 source line(s).
