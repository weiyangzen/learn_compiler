# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyModule.h

## Purpose
`ClangTidyModule.h` defines clang-tidy module registration abstractions and the check factory map.

## Important APIs/Data Structures
Important types are `ClangTidyCheckFactories`, `ClangTidyCheckFactories::CheckFactory`, templated `registerCheck<CheckType>()`, `eraseCheck()`, `createChecks()`, `createChecksForLanguage()`, `ClangTidyModule`, and `ClangTidyModuleRegistry` as an LLVM registry specialization.

## Control Flow
A module implements `addCheckFactories()` and optionally `getModuleOptions()`. Static registry entries instantiate modules, modules populate a `ClangTidyCheckFactories`, and the factory creates concrete checks based on context filters and language support.

## Dependencies
The header depends on LLVM `StringMap`, `StringRef`, `Registry`, functional/memory utilities, `ClangTidyOptions`, and forward declarations for checks/context.

## Integration Points
Every clang-tidy module, including Abseil, uses this API to expose checks. `ClangTidy.cpp` iterates `ClangTidyModuleRegistry::entries()` to collect factories and default options.

## Risks
Factory names are the external check identifiers, so renames affect user configs and tests. The templated registration assumes a constructor `(StringRef, ClangTidyContext *)`. Registry behavior depends on static initialization and linker retention.

## Test/Build Signals
Build signals are module object files registering successfully and checks constructing through factories. Runtime signals include `-list-checks`, option discovery, and enabled checks running only when language support permits.

