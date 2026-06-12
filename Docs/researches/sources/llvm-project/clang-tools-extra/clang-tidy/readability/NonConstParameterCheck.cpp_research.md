# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/NonConstParameterCheck.cpp

## Purpose
Implements a readability check that finds pointer parameters to integer or floating data that can be changed to pointer-to-const.

## Important APIs/Data Structures
The check maintains a `DenseMap<const ParmVarDecl *, ParmInfo>` in the header, where each parameter records whether it is referenced and whether it can still be const. The recursive `markCanNotBeConst` routine analyzes expression usage to invalidate const eligibility.

## Control Flow
Matchers add parameters, constructors, declaration references, usage statements, and initialized variables. `check` adds eligible parameters, marks references, marks unsafe usages from assignments, calls, constructors, returns, unary operators, and variable initializers, and handles constructor initializers. At end of translation unit, `diagnoseNonConstParameters` emits diagnostics and inserts `const ` into all redeclarations for eligible referenced parameters.

## Dependencies
Depends on clang AST matchers, expression/type APIs, redeclaration iteration, and clang fix-it hints.

## Integration Points
The delayed `onEndOfTranslationUnit` design lets the check combine information across the whole TU before diagnosing. It avoids virtual and overridden methods to avoid API compatibility changes.

## Risks
The analysis is conservative and expression-shape-driven; missed write-like usages can produce unsafe suggestions, while broad invalidation can suppress useful diagnostics. It only considers non-const pointer parameters whose pointee is integer or floating type.

## Test/Build Signals
Tests should cover referenced and unused parameters, assignments, dereferences, increments, calls by pointer and non-const reference, constructors, returns, arrays, dependent and unresolved constructs, redeclarations, virtual/override methods, and fix-it placement.
