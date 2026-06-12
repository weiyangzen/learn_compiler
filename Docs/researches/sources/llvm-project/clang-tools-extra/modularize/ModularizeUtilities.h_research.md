# Research: sources/llvm-project/clang-tools-extra/modularize/ModularizeUtilities.h

## Purpose
This header declares `Modularize::ModularizeUtilities`, the shared utility class used by the modularize tool to load inputs, manage module maps, and expose normalized header/problem/dependency lists.

## Important APIs/data structures
Public input members include `InputFilePaths`, `HeaderPrefix`, and `ProblemFilesPath`. Public output members include `HeaderFileNames`, `Dependencies`, `HasModuleMap`, `MissingHeaderCount`, `GoodFileNames`, and `ProblemFileNames`. Public methods include construction/factory, `loadAllHeaderListsAndDependencies()`, `doCoverageCheck()`, problem/good file additions, display helpers, and static utilities `getCanonicalPath()`, `isHeader()`, and `getDirectoryFromPath()`.

## Control flow
Callers construct the utility, load all input-derived state, optionally run coverage checks, and then use exposed lists for compilation checks or module-map generation. Protected helpers load a single header list, problem list, or module map and recursively collect module or umbrella headers.

## Dependencies
The declaration depends on `Modularize.h`, Clang diagnostics, file/source managers, language/target options, text diagnostics, header search, module map, preprocessor-related headers, LLVM vectors/string sets, and standard containers.

## Integration points
`Modularize.cpp` owns the main instance and uses its loaded lists for `ClangTool` runs. `CoverageChecker` is created through `doCoverageCheck()`. `ModuleAssistant.cpp` consumes the header/problem/dependency outputs when generating a module map.

## Risks
Many data members are public, so the class is closer to a mutable context object than an encapsulated service. The Clang infrastructure members must be initialized consistently for module-map parsing. The static header-extension policy is narrow and affects both module-map loading and coverage checking.

## Test/build signals
Compilation verifies compatibility with Clang module-map/header-search APIs. Runtime signals include populated `HeaderFileNames`, `HasModuleMap` after module-map inputs, `MissingHeaderCount` for unresolved module-map headers, and coverage-check return codes.
