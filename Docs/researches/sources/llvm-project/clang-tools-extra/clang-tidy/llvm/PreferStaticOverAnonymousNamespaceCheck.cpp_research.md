# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferStaticOverAnonymousNamespaceCheck.cpp

## Purpose
Implements an LLVM style check that discourages function and optionally variable definitions inside anonymous namespaces when `static` or out-of-namespace definitions are preferred.

## Important APIs/Data Structures
Important pieces are custom matchers `isInMacro`, `isLocalVariable`, `isLexicallyInAnonymousNamespace`, options `AllowVariableDeclarations` and `AllowMemberFunctionsInClass`, and diagnostic branches in `check()`.

## Control Flow
The constructor reads options and `storeOptions` persists them. `registerMatchers` matches function definitions lexically inside anonymous namespaces while excluding macros and optionally member functions in class contexts. If variables are not allowed, it also matches non-local, non-parameter variable definitions. `check()` reports tailored diagnostics for class members, static functions, ordinary functions, static variables, and ordinary variables.

## Dependencies
Depends on Clang AST matchers, declaration context traversal, clang-tidy options, and diagnostics.

## Integration Points
Registered as `llvm-prefer-static-over-anonymous-namespace`. It encodes LLVM linkage style and can be tuned by options.

## Risks
The check reports but does not rewrite, because moving declarations out of anonymous namespaces is potentially invasive. Lexical context is used, so unusual declaration/context combinations need care. Option defaults allow variable declarations and in-class member functions.

## Test/Build Signals
Build signal is LLVM module compilation. Tests should cover functions, static functions, member functions, variables with both option values, macro expansions, local variables, and option serialization.
