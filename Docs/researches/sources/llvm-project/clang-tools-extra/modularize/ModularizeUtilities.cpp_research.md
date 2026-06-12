# Research: sources/llvm-project/clang-tools-extra/modularize/ModularizeUtilities.cpp

## Purpose
This file implements utility support for `modularize`: loading header-list files, problem-file lists, and module maps; extracting module headers; running coverage checks; and normalizing/displaying file lists.

## Important APIs/data structures
`ModularizeUtilities` owns input paths, header prefix, problem-file path, output lists (`HeaderFileNames`, `GoodFileNames`, `ProblemFileNames`), `DependencyMap`, module-map state, and Clang infrastructure objects (`LangOptions`, diagnostics, target info, file/source managers, header search, loaded `ModuleMap`s). A local `ModuleMapTargetOptions` supplies the default target triple.

## Control flow
Construction initializes the Clang objects required to parse module maps. `loadAllHeaderListsAndDependencies()` iterates input paths, loading `.modulemap` files through `loadModuleMap()` and other files as header lists through `loadSingleHeaderListsAndDependencies()`, then optionally loads problem headers. Header-list loading resolves relative paths against either the list-file directory, current directory, or `-prefix`, parses optional colon-separated dependencies, canonicalizes paths, and fills `Dependencies`. Module-map loading obtains the module-map file, parses it with Clang's `ModuleMap`, collects normal headers and umbrella-directory contents, tracks missing headers, and stores the map for later coverage checks.

## Dependencies
The implementation uses `ModularizeUtilities.h`, `CoverageChecker.h`, Clang source manager/compiler/frontend/module-map support, LLVM memory buffers, path/filesystem helpers, file utilities, and raw streams.

## Integration points
`Modularize.cpp` calls this class before all compile checks and assistant generation. `doCoverageCheck()` constructs a `CoverageChecker` for each loaded module map. `ModuleAssistant.cpp` consumes its loaded header/problem/dependency collections.

## Risks
Path resolution behavior depends on whether `HeaderPrefix` is supplied and whether paths are absolute. `doCoverageCheck()` indexes `InputFilePaths` by module-map index, which assumes loaded module maps correspond positionally to input paths. Umbrella-directory collection records dependents rather than direct top-level headers in some cases, and private/textual/excluded headers are intentionally ignored.

## Test/build signals
Successful behavior is visible through populated header/dependency lists, missing-header diagnostics during module-map parsing, coverage-check error codes, and optional display of problem/good/combined file lists.
