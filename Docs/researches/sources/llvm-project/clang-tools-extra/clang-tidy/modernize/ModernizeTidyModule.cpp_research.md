# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ModernizeTidyModule.cpp

## Purpose
Registers the clang-tidy `modernize` module and maps user-facing check names to their concrete check classes.

## Important APIs/Data Structures
Uses `ClangTidyModule`, `ClangTidyCheckFactories`, and `ClangTidyModuleRegistry::Add`. `ModernizeModule::addCheckFactories` is the only behavioral API in this file.

## Control Flow
Static module initialization constructs registry entry `X`, whose factory callback calls `addCheckFactories`. The method performs a linear sequence of `registerCheck<T>` calls for all modernize checks, including every check in this work item.

## Dependencies
Depends on `../ClangTidy.h`, `../ClangTidyModule.h`, and all included modernize check headers. It does not depend on AST matchers except for an unused namespace import.

## Integration Points
The registered names such as `modernize-pass-by-value`, `modernize-use-nullptr`, and `modernize-use-ranges` are the command-line and configuration surface for clang-tidy users. `ModernizeModuleAnchorSource` forces linkers to keep this translation unit so registration happens.

## Risks
Name/class mismatches or missing includes would make checks unavailable or bind the wrong implementation. Static registration order is simple, but adding a check requires updating this file and the build system elsewhere.

## Test/Build Signals
Build failures surface missing headers or class names. Functional tests should verify `clang-tidy -list-checks` exposes registered `modernize-*` names and that invoking each name dispatches to the intended check.
