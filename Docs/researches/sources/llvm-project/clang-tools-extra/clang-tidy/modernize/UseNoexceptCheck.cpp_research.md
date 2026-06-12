# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNoexceptCheck.cpp

## Purpose
Implements `modernize-use-noexcept`, replacing deprecated dynamic exception specifications with `noexcept`, `noexcept(false)`, a configured macro, or removal.

## Important APIs/Data Structures
Uses `FunctionDecl`, `ParmVarDecl`, `FunctionProtoType`, `FunctionProtoTypeLoc`, and exception specification source ranges.

## Control Flow
Matchers bind functions with dynamic exception specs and function/member-pointer parameter types containing dynamic exception specs. `check` extracts the relevant `FunctionProtoType` and source range, skips unresolved exception specs, computes replacement text based on nothrow status, destructor/operator-delete special cases, `UseNoexceptFalse`, and `ReplacementString`, then emits a replacement when valid.

## Dependencies
Depends on AST context, AST matchers, and lexer file-range conversion/source text.

## Integration Points
Registered as `modernize-use-noexcept`. Options are `ReplacementString` and `UseNoexceptFalse`. Enabled for C++11 and later.

## Risks
Parameter function-pointer type location traversal is sensitive to parentheses and pointer/member-pointer nesting. A non-empty replacement macro is used only for nothrow specs; throwing specs may be removed depending on options.

## Test/Build Signals
Tests should cover `throw()`, `throw(T)`, destructors, delete operators, function pointer parameters, member function pointer parameters, unresolved specs, macro replacement, and `UseNoexceptFalse`.
