# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/inconsistent-declaration-parameter-name-macros.cpp

## Purpose
This test verifies `readability-inconsistent-declaration-parameter-name` when macro-origin declarations are included in checking. It sets `IgnoreMacros: false`.

## Important APIs/Data Structures
The file defines `MACRO()` expanding to `void f(int x)`, `struct S1`, `struct S2`, macro `DEFINITION(name, parameter)`, and macro `DECLARE_FUNCTION_WITH_PARAM_NAME(function_name, param_name)`.

## Control Flow
There is little runtime flow. The checker compares parameter names across macro-expanded declarations, out-of-line member definitions, and repeated macro-generated free function declarations. It also emits notes that trace macro expansion locations.

## Dependencies
The test depends on `%check_clang_tidy`, inline configuration, and FileCheck note matching through `CHECK-NOTES`.

## Integration Points
It integrates declaration matching with clang source locations for macro expansions. It also checks diagnostics where definitions are generated from token pasting.

## Risks
Macro locations can point to scratch buffers or expansion sites, so diagnostics may become unhelpful or unstable. Token-pasted member definitions can make parameter-name comparison difficult.

## Test/Build Signals
Expected warnings and notes identify the declaration, definition, macro expansion, and differing parameter names. The final macro-generated duplicate declarations must also report inconsistency.
