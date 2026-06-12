# Research: sources/llvm-project/clang-tools-extra/modularize/CoverageChecker.cpp

## Purpose
This file implements module-map coverage checking for `modularize`: it finds headers referenced by a loaded `clang::ModuleMap`, scans the filesystem for candidate headers, and warns about headers not accounted for by the module map.

## Important APIs/data structures
`CoverageChecker` stores `ModuleMapPath`, include-path filters, command-line arguments for umbrella preprocessing, a `clang::ModuleMap*`, `ModuleMapHeadersSet`, `FileSystemHeaders`, and `UnaccountedForHeaders`. Local frontend classes (`CoverageCheckerCallbacks`, `CoverageCheckerConsumer`, `CoverageCheckerAction`, `CoverageCheckerFrontendActionFactory`) collect headers included from umbrella headers through `PPCallbacks::InclusionDirective`.

## Control flow
`doChecks()` collects module headers, scans filesystem headers, compares both sets, and returns warning/error status through `std::error_code`. `collectModuleHeaders()` walks all modules, handles umbrella headers by preprocessing them, handles umbrella directories by recursive directory scanning, records normal headers, and recurses into submodules. `collectFileSystemHeaders()` determines the module-map directory and scans either the whole tree or relative `-I` subtrees. `findUnaccountedForHeaders()` reports warnings for filesystem headers absent from the module-map set.

## Dependencies
The implementation uses `CoverageChecker.h`, `ModularizeUtilities`, Clang frontend/tooling/preprocessor/module-map APIs, LLVM command-line/path/filesystem utilities, and `ClangTool` with a `FixedCompilationDatabase`.

## Integration points
`ModularizeUtilities::doCoverageCheck()` constructs this checker for each loaded module map. Umbrella-header processing integrates with Clang's preprocessor so includes nested under an umbrella header can be credited as covered.

## Risks
`InclusionDirective()` assumes `File` is present and dereferences it, which can be risky for unresolved includes during umbrella preprocessing. Coverage matching relies on canonical path normalization and a limited header extension policy (`.h`, `.inc`, or no extension). Absolute include paths passed as coverage filters are rejected because filters must be relative to the module-map file.

## Test/build signals
A clean coverage check returns error code 0; unaccounted headers produce warnings and code 1; scanning/preprocessing/path failures produce code 2. Build coverage depends on Clang Tooling and preprocessor callback APIs staying compatible.
