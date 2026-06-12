# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MacroRepeatedSideEffectsCheck.cpp

## Purpose
Implements a preprocessor check that warns when a macro argument with side effects is expanded more than once in a macro body.

## Important APIs/Data Structures
Defines `MacroRepeatedPPCallbacks` with `MacroExpands`, `countArgumentExpansions`, and `hasSideEffects`. It works with `MacroInfo`, `MacroArgs`, `Token`, builtin IDs, and a token stack for nested replacement scanning.

## Control Flow
`registerPPCallbacks` installs the callback. On each macro expansion, `MacroExpands` skips argument expansions and macros with complex keywords, counts each parameter's occurrences in the replacement list, checks whether the corresponding argument tokens contain side effects, and emits a warning plus a note at the macro definition when repeated.

## Dependencies
Depends on `Builtins`, `CompilerInstance`, `MacroArgs`, `PPCallbacks`, `Preprocessor`, and `<stack>`. It is entirely token/preprocessor based.

## Integration Points
Integrated through PP callbacks and clang-tidy diagnostics. It reasons at macro expansion sites rather than AST expressions, so it can catch code before semantic AST lowering loses macro structure.

## Risks
Side-effect detection is necessarily token based and conservative. The implementation explicitly skips complex macro bodies with control-flow keywords, nested macros, or `__builtin_constant_p` situations to avoid misleading diagnostics.

## Test/Build Signals
Tests should cover repeated `++`, assignments, function calls, safe repeated literals, builtins, nested macros, skipped keyword-containing macros, argument expansions, and definition notes. Build signals include `MacroArgs` and preprocessor token iteration compatibility.
