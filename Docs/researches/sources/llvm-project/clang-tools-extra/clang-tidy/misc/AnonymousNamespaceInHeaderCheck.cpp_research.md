# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/AnonymousNamespaceInHeaderCheck.cpp

## Purpose
Implements a misc check that warns when anonymous namespaces appear in header files.

## Important APIs/Data Structures
Important APIs are the matcher for `namespaceDecl(isAnonymous())`, `utils::isPresumedLocInHeaderFile`, and the diagnostic in `check()`.

## Control Flow
The matcher binds anonymous namespace declarations. `check()` validates the begin location, uses presumed-location header detection with configured header extensions, and emits a warning only for header files.

## Dependencies
Depends on Clang AST matchers, namespace declarations, clang-tidy diagnostics, and `FileExtensionsUtils`.

## Integration Points
Registered by the misc clang-tidy module through the broader misc CMake/module infrastructure. It overlaps stylistically with Google namespace rules but is a generic misc check.

## Risks
The check relies on presumed locations, so `#line` directives can influence header detection. It has no fix-it because replacing anonymous namespaces in headers requires semantic decisions.

## Test/Build Signals
Build signal is inclusion in `clangTidyMiscModule`. Tests should cover headers, source files, invalid locations, configured header extensions, and `#line` behavior.
