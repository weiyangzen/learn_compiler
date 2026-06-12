# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UseInternalLinkageCheck.cpp

## Purpose
Implements the `misc-use-internal-linkage` clang-tidy check. It finds file-local functions, variables, and named tag declarations that are defined only in the main source file and can be given internal linkage, usually by inserting `static` for functions and variables or by recommending an anonymous namespace for C++.

## Important APIs/data structures
The file specializes `OptionEnumMapping<UseInternalLinkageCheck::FixModeKind>` for `None` and `UseStatic`. It defines local AST matchers such as `isFirstDecl`, `isAllRedeclsInMainFile`, `isInImportableModuleUnit`, `isAllocationOrDeallocationOverloadedFunction`, and `isExplicitlyExternC`. `isInMainFile` uses `SourceManager` and `FileExtensionsSet` to reject header expansions across include chains.

## Control flow
Construction reads `FixMode`, `AnalyzeFunctions`, `AnalyzeVariables`, and `AnalyzeTypes`, warning if all analysis is disabled. `registerMatchers` builds a common declaration predicate, then registers separate matchers for functions, variables, and C++ tags. `check` dispatches by bound node name, filters C++ file-scope `const` variables, emits diagnostics, and conditionally attaches `static` insertions.

## Dependencies
Depends on clang AST matchers, `SourceManager`, module metadata, token/source locations, overloaded operator metadata, and `../utils/FileExtensionsUtils.h`.

## Integration points
The header exposes the check class; the modern clang-tidy module registers it elsewhere. Options are persisted through `storeOptions`.

## Risks
Incorrect source-location classification could warn for headers or generated expansions. The check intentionally avoids macros, importable module units, explicit specializations, extern C declarations, overloaded global allocation functions, thread storage, and friends to avoid semantic changes.

## Test/build signals
Build requires `clangASTMatchers`, `clangBasic`, and clang-tidy utilities. Tests should cover options, C versus C++ `const`, anonymous namespace exclusions, module-unit exclusions, and fix-it suppression in macros.
