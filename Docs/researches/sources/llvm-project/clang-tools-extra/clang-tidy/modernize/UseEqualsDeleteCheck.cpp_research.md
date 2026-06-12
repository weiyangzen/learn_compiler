# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEqualsDeleteCheck.cpp

## Purpose
Implements `modernize-use-equals-delete`, recommending `= delete` for unimplemented private special member functions and public placement for deleted functions.

## Important APIs/Data Structures
Defines AST matchers `hasAnyDefinition`, `isUsed`, `isSpecialFunction`, and `hasPublicOverload`. Uses `CXXMethodDecl` and lexer end-token computation.

## Control Flow
The first matcher finds private special member functions with no definition, not used, and in classes whose other non-private-special methods are all defined. The second matcher finds deleted non-public methods that are special functions or have public overloads. `check` inserts ` = delete` after an undeclared private special function or emits a relocation diagnostic for deleted non-public functions.

## Dependencies
Depends on AST context/matchers and lexer token-end utilities.

## Integration Points
Registered as `modernize-use-equals-delete`. Option `IgnoreMacros` defaults to true. Traversal ignores non-spelled nodes.

## Risks
The check cannot automatically move methods to public sections. It avoids classes with other undefined methods to reduce false positives but still infers intent from declarations.

## Test/Build Signals
Tests should cover private undefined copy/move/default/destructor/operator functions, used functions, existing definitions, public overloads, deleted private methods, macros, and class method-definition exclusions.
