# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UseAnonymousNamespaceCheck.cpp

## Purpose
Implements a C++ check that warns on global-scope `static` functions and variables in source files, suggesting anonymous namespaces instead.

## Important APIs/Data Structures
Custom matchers identify declarations in header files, member functions, and static data members. Header detection uses `utils::isExpansionLocInHeaderFile` and configured header extensions.

## Control Flow
`registerMatchers` matches static storage class function declarations that are not in headers, anonymous namespaces, or member functions. It also matches static storage class variable declarations that are not in headers, anonymous namespaces, static locals, static data members, or const-qualified. `check` emits a diagnostic naming the matched variable or function.

## Dependencies
Uses clang AST matchers, AST context/source manager, and file extension utilities.

## Integration Points
Registered as `misc-use-anonymous-namespace`; C++ only and shares header extension configuration with clang-tidy.

## Risks
Const-qualified static variables are excluded. Header detection is extension-based, so configuration affects diagnostics.

## Test/Build Signals
Tests should cover source versus header files, functions, variables, const statics, static locals, static data members, anonymous namespaces, and member functions.
