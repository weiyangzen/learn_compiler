# Research: sources/llvm-project/clang-tools-extra/clangd/TidyProvider.cpp

## Purpose
`TidyProvider.cpp` implements factories that assemble `tidy::ClangTidyOptions` for clangd from environment defaults, clangd config, `.clang-tidy` files, explicit check additions, and unusable-check suppression.

## Important APIs/data structures
`provideEnvironment()`, `provideDefaultChecks()`, `addTidyChecks()`, `disableUnusableChecks()`, `provideClangTidyFiles()`, `provideClangdConfig()`, `combine()`, `getTidyOptionsForFile()`, `isRegisteredTidyCheck()`, and `isFastTidyCheck()` are the exported functions. Internal helpers include `DotClangTidyCache`, `DotClangTidyTree`, and `mergeCheckList()`.

## Control flow
Providers mutate a `ClangTidyOptions` object in order. `.clang-tidy` lookup walks ancestors, caches file contents with staleness bounds, parses YAML with diagnostics, and merges inherited parents before child config. `getTidyOptionsForFile()` starts from cached tidy defaults with an empty check list, then applies the selected provider chain.

## Dependencies
The implementation depends on clang-tidy option parsing, clang-tidy module registry, clangd `Config`, `FileCache`, logging, path helpers, `ThreadsafeFS`, LLVM string utilities, process environment APIs, and `TidyFastChecks.inc`.

## Integration points
This file sits between clangd diagnostics configuration and clang-tidy execution. It consumes project/user config and exposes check registration/speed queries used to validate or filter clang-tidy checks.

## Risks
Config lookup assumes absolute filenames. `.clang-tidy` caches are stale for up to five seconds. Default options are deliberately leaked static state. Disabled-check glob construction must preserve leading minus semantics, and registry enumeration is link-time dependent.

## Test/build signals
Build signals include successful inclusion of generated `TidyFastChecks.inc` and clang-tidy registry linkage. Runtime signals include parsed config diagnostics in logs, merged check lists matching provider order, and `isRegisteredTidyCheck()` recognizing linked check factories.
