# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/LambdaFunctionNameCheck.cpp

## Purpose
Implements detection of predefined function-name expressions such as `__func__`, `__FUNCTION__`, and related macro spellings inside lambdas, where the expansion names the lambda call operator rather than the enclosing function users often expect.

## Important APIs/Data Structures
Uses `MacroExpansionsWithFileAndLine` as PP callback state to track macro expansions containing `__FILE__` and `__LINE__`. The matcher binds predefined expressions as `E` and enclosing functions as `fn`. Option `IgnoreMacros` controls whether macro-origin diagnostics are suppressed.

## Control Flow
The constructor reads `IgnoreMacros`; `registerPPCallbacks` records macro expansion context; `registerMatchers` finds predefined expressions inside lambdas. `check` skips ignored macro contexts, determines the predefined identifier spelling, and warns that it expands to the lambda call operator name.

## Dependencies
Depends on `ASTContext`, `DeclCXX`, `ASTMatchFinder`, `ASTMatchers`, `CompilerInstance`, `MacroInfo`, and `Preprocessor`. It uses both AST and preprocessor data.

## Integration Points
Integrated as a C++11-or-later check with PP callbacks. It also participates in option storage for `IgnoreMacros`, making macro-heavy projects configurable.

## Risks
Macro handling is heuristic, especially around macros that combine predefined identifiers with `__FILE__`/`__LINE__`. Suppressing macro warnings can hide real issues, while enabling them may flag logging macros intentionally used inside lambdas.

## Test/Build Signals
Tests should include direct predefined expressions, lambda-in-function contexts, macro expansions, `IgnoreMacros` true/false, macros with file/line tokens, and non-lambda uses. Build signals include PP callback registration and predefined-expression API stability.
