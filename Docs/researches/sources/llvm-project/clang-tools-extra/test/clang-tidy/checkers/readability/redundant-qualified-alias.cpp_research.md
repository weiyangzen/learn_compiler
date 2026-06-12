# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-qualified-alias.cpp

## Purpose
Tests `readability-redundant-qualified-alias`, replacing aliases like `using Foo = ns::Foo;` with using-declarations where valid.

## Important APIs/Data Structures
Defines nested namespaces, structs, enums, typedefs, alias templates, dependent contexts, attributes, comments, macros, and option `OnlyNamespaceScope`. It also has C++23-specific suffix coverage.

## Control Flow
Multiple RUN lines compare default, namespace-only, and C++23 behavior. Positive aliases get diagnostics/fixes; negative aliases involve attributes, templates, pointers, dependent names, macros, or non-namespace scopes.

## Dependencies
Requires C++11-or-later and C++23-or-later runs, clang name lookup, alias declaration analysis, macro/source range handling, and option parsing.

## Integration Points
Central regression fixture for converting redundant type aliases into using-declarations while respecting language and scope rules.

## Risks
A type alias is not always equivalent to a using-declaration, especially with attributes, templates, elaborated types, local scopes, and macros. Wrong fixes can change visibility or syntax.

## Test/Build Signals
Passing requires 58 diagnostic checks and 11 fix checks across default, `NS`, and C++23 suffixes.
