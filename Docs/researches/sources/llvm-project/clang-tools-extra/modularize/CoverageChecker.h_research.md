# Research: sources/llvm-project/clang-tools-extra/modularize/CoverageChecker.h

## Purpose
This header declares `Modularize::CoverageChecker`, the class responsible for checking whether a module map covers all relevant headers in the filesystem.

## Important APIs/data structures
`CoverageChecker` stores constructor inputs (`ModuleMapPath`, `IncludePaths`, `CommandLine`, `ModMap`) and internal collections (`ModuleMapDirectory`, `ModuleMapHeadersSet`, `FileSystemHeaders`, `UnaccountedForHeaders`). Public APIs include the constructor, `createCoverageChecker()`, `doChecks()`, module-header collection methods, umbrella-header collection methods, filesystem-header collection methods, and `findUnaccountedForHeaders()`.

## Control flow
The intended sequence is factory construction, `doChecks()`, `collectModuleHeaders()`, `collectFileSystemHeaders()`, and `findUnaccountedForHeaders()`. Helper overloads recursively process a specific `clang::Module`, umbrella directory, umbrella header, include path, or callback-reported umbrella include.

## Dependencies
The declaration includes Clang diagnostics, file manager, language/target options, text diagnostics, header search, module map, preprocessor, LLVM string sets, and host target parsing headers.

## Integration points
The checker is created by `ModularizeUtilities` after module maps are parsed. Its callback-facing method `collectUmbrellaHeaderHeader()` is used by implementation-local preprocessor callbacks in `CoverageChecker.cpp`.

## Risks
The header exposes several methods that are public only because `doChecks()` and callback helpers share the same class; callers could invoke collection methods out of order and observe incomplete internal state. The implementation depends on a non-owning `clang::ModuleMap*`, so the caller must keep the module map alive during checking.

## Test/build signals
Compilation of this header verifies compatibility with Clang module-map and preprocessor types. Runtime success is indicated by `doChecks()` returning 0 for full coverage, 1 for coverage warnings, and 2 for hard errors.
