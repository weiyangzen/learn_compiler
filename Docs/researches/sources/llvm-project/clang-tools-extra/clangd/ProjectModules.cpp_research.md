# Research: sources/llvm-project/clang-tools-extra/clangd/ProjectModules.cpp

## Purpose
This file implements clangd's project-module discovery facade. It combines compile-command-derived module information with dependency-scanner-derived information so `ModulesBuilder` can resolve C++20 module imports to source files.

## Important APIs/Data Structures
Important internals are `ParsedCompileCommandInfo`, `parseCompileCommandInfo()`, `ModuleDependencyScanner`, `ScanningAllProjectModules`, `CompileCommandsProjectModules`, and `CompoundProjectModules`. Compile-command parsing records producer BMI outputs and consumer `-fmodule-file=<module>=<bmi>` mappings. The scanner uses Clang dependency scanning to produce P1689 module dependency information.

## Control Flow
`getProjectModules()` returns `CompoundProjectModules`. For required modules and module name for source, the compound layer uses scanning because it is current enough for single-file queries. For `getSourceForModuleName()`, it first asks `CompileCommandsProjectModules` to map the consumer's module name to a BMI and then back to the producer source; it validates that source by scanning it and falls back to global scanning if unavailable or stale. Compile-command indexes are built lazily from all files in two passes: BMI output to source, then consumer module-name mappings to producer sources.

## Dependencies
The implementation depends on clangd compiler/path/logging support, `ThreadsafeFS`, Clang dependency scanning service/tooling, tooling compile commands, LLVM command-line tokenization/response-file expansion, path normalization, string maps/sets, and host triple detection for Windows/GNU tokenization.

## Integration Points
`ModulesBuilder` calls this through the `ProjectModules` interface. The compile-command backend integrates with build systems that already emit module BMI relationships, while the scanning backend supports projects without complete module metadata. Command manglers are propagated to both backends and reset compile-command indexes when changed.

## Risks
Compile commands can be stale, incomplete, or ambiguous; the compound layer validates only the recovered source's module name before trusting it. Scanning the whole project is expensive and delayed until fallback source lookup needs it. Duplicate module names are supported better by compile-command context than by global scanning, but ambiguity can still produce empty results. `parseCompileCommandInfo()` only recognizes specific output/module flags and relies on response-file expansion.

## Test/Build Signals
Tests should cover parsing `--precompile -o`, `-fmodule-output`, and `-fmodule-file=` forms; relative path normalization; command mangling; duplicate module names; stale compile-command fallback; scanner failure logging; lazy indexing; and state reset after mangler changes. Build signals include Clang dependency scanning/P1689 API changes and compile-command flag spelling changes.
