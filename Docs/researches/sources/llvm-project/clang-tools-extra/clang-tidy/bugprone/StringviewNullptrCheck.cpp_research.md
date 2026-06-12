# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringviewNullptrCheck.cpp

## Purpose
Detects construction or assignment of string-view-like objects from null pointers, which violates string_view preconditions.

## Important APIs/Data Structures
`StringviewNullptrCheck` stores configured string-view type names, matcher option behavior, and helpers around constructor/assignment call detection. Includes visible here: `StringviewNullptrCheck.h`, `../utils/TransformerClangTidyCheck.h`, `clang/AST/Decl.h`, `clang/AST/OperationKinds.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Tooling/Transformer/RangeSelector.h`, `clang/Tooling/Transformer/RewriteRule.h`, `clang/Tooling/Transformer/Stencil.h`. Defined functions/methods include `StringviewNullptrCheck::StringviewNullptrCheck`, `utils::TransformerClangTidyCheck`. Custom AST matchers declared here include `InitListExpr, initCountIs, unsigned, N`, `VarDecl, isDirectInitialization`.

## Control Flow
Options populate the type-name list; matchers bind constructors, assignments, and comparison-like sites involving null pointer constants; `check()` reports the unsafe string_view-nullptr usage.

## Dependencies
Uses AST matchers, option parsing, C++ language gating, null pointer expression recognition, and clang-tidy diagnostics. Includes visible here: `StringviewNullptrCheck.h`, `../utils/TransformerClangTidyCheck.h`, `clang/AST/Decl.h`, `clang/AST/OperationKinds.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Tooling/Transformer/RangeSelector.h`, `clang/Tooling/Transformer/RewriteRule.h`, `clang/Tooling/Transformer/Stencil.h`. Defined functions/methods include `StringviewNullptrCheck::StringviewNullptrCheck`, `utils::TransformerClangTidyCheck`. Custom AST matchers declared here include `InitListExpr, initCountIs, unsigned, N`, `VarDecl, isDirectInitialization`.

## Integration Points
Coordinates with `StringConstructorCheck` for duplicate avoidance and supports custom string-view type names through options.

## Risks
Aliases and wrapper types require correct configuration; nullness hidden behind variables or factory functions can be missed; some APIs may intentionally accept null sentinel values outside standard string_view semantics.

## Test/Build Signals
Signals include type option serialization, C++17/string-view-like matching, constructor and assignment paths, and diagnostics for `nullptr`/null pointer constants.
