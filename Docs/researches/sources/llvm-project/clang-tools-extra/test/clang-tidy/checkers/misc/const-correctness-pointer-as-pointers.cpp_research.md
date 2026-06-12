# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/const-correctness-pointer-as-pointers.cpp

## Purpose
This regression test validates misc-const-correctness diagnostics and optional fixes for values, parameters, pointers, templates, transforms, configuration, and language-mode boundaries.

## Important APIs/Data Structures
- Checker under test: `misc-const-correctness`.
- Top-level execution is defined by file-local `RUN` comments.
- Includes: `<memory>`, `<vector>`.
- Types modeled: `T`, `UniquePtrData`.
- Callable declarations/examples include: `pointee_to_const`, `array_of_pointer_to_const`, `template_fn`, `instantiate`, `ignore_const_alias`, `function_pointer_basic`, `takeNonConstRef`, `ignoreNonConstRefOps`, `pointer_to_pointer_param`, `pass_address_to_pointer_to_pointer`, `void_pointer_to_pointer_param`, `pass_address_to_void_pointer_to_pointer`.
- Expected diagnostics are encoded with 4 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 4 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: [[@LINE-1]]:3: warning: pointee of variable 'p_local0' of type 'int *' can be declared 'const'`
- `CHECK-FIXES: int const*p_local0 = &a[0];`
- `CHECK-MESSAGES: [[@LINE-1]]:3: warning: pointee of variable 'p_local0' of type 'int *[1]' can be declared 'const'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The checker tracks variable or parameter uses through assignments, calls, casts, and template contexts before deciding whether adding const is valid.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Header dependencies are intentionally synthetic or local: `<memory>`, `<vector>`.
- Important command options: `-config`, `-fno-delayed-template-parsing`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `misc-const-correctness`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s misc-const-correctness %t \` `-config='{CheckOptions: {\` plus 9 more `RUN` line(s).
- FileCheck signal includes 4 diagnostic marker(s), 4 fix marker(s).
- Local size signal: 176 source line(s).
