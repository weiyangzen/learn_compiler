# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReturnBracedInitListCheck.cpp

## Purpose
Implements `modernize-return-braced-init-list`, replacing redundant `return T(args);` with `return {args};` when safe.

## Important APIs/Data Structures
Uses AST matchers for `ReturnStmt`, `FunctionDecl`, `CXXConstructExpr`, and container-specific constructor patterns. Fix-its use constructor expression locations and paren/brace ranges.

## Control Flow
The matcher finds return statements whose value is a non-list, non-explicit constructor call, excluding initializer-list descendants and selected standard container size/value constructors. `check` skips macros, requires the function return type and constructed type to match canonically, verifies argument types match constructor parameter types, removes the constructor name, and changes parentheses to braces.

## Dependencies
Depends on AST context/matchers and lexer source range utilities.

## Integration Points
Registered as `modernize-return-braced-init-list`. Traversal ignores implicit nodes unless spelled in source.

## Risks
List initialization can alter overload resolution or narrowing behavior, so explicit constructors, initializer lists, and known semantically different container constructors are excluded. Parameter/argument type checks are a final guard.

## Test/Build Signals
Tests should cover matching return type, mismatched return type, explicit constructors, initializer-list constructors, container count/value constructors, macros, and argument type mismatches.
