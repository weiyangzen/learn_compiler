# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MakeMemberFunctionConstCheck.cpp

## Purpose
Implements `readability-make-member-function-const`, which finds non-static member functions that appear to use `this` only in const-safe ways and suggests adding `const` to the method declaration and definition.

## Important APIs/Data Structures
Several custom matchers filter unsuitable methods: static, trivial body, dependent bases, templates, dependent context, macro-defined signatures, and canonical declarations inside macros. `FindUsageOfThis` is a `RecursiveASTVisitor` that classifies `this` usage as unused, const, or non-const by inspecting parent expressions, casts, member access, unresolved members, and const casts.

## Control Flow
`registerMatchers` matches user-provided, non-virtual, non-const, non-static C++ method definitions that are not constructors/destructors/templates/dependent/macro-backed and whose body satisfies `usesThisAsConst`. `check` diagnoses the definition and inserts ` const` after the function parameter list. If the canonical declaration differs from the definition, it inserts the same fix-it there too.

## Dependencies
Uses AST matchers, recursive visitors, `ASTContext` parent maps, `Lexer` source-range validation, and C++ method declaration APIs.

## Integration Points
Backs `MakeMemberFunctionConstCheck.h` and only runs in C++ language mode. It coordinates definition and canonical declaration edits through redeclaration information.

## Risks
Logical constness is heuristic. The visitor treats unresolved members and `const_cast` as non-const, and is conservative around private const member functions returning mutable access. Macro signature detection avoids invalid insertions but may skip legitimate candidates.

## Test/Build Signals
Tests should cover public/private member access, const casts, unresolved calls, overloaded declarations, out-of-line definitions, templates, dependent bases, virtual/override methods, lambdas, macros, and insertion point correctness.
