# Research: sources/llvm-project/clang-tools-extra/clangd/index/StdLib.cpp

## Purpose
This file implements eager standard-library indexing for clangd so standalone files and small projects can get useful completion results before project-wide indexing has run.

## Important APIs/Data Structures
Important helpers include `langFromOpts()`, `mandatoryHeader()`, `standardFromOpts()`, `buildUmbrella()`, `getStdlibUmbrellaHeader()`, `filter()`, `indexStandardLibrary()` overloads, `StdLibSet::add()`, and `StdLibSet::isBest()`. `StdLibLocation` carries canonical paths where standard-library headers were found.

## Control Flow
`getStdlibUmbrellaHeader()` lazily builds a C or C++ virtual source file containing guarded includes for all known standard-library headers. `StdLibSet::add()` checks config, language-version freshness, and header-search paths for mandatory headers, then atomically records the best seen standard. `indexStandardLibrary()` remaps the current input to the umbrella source, prepares a compiler instance, parses it, indexes header symbols via `indexHeaderSymbols()`, filters transitively included non-stdlib symbols, and returns a `SymbolSlab`.

## Dependencies
It depends on compiler setup utilities, clangd config, `SymbolCollector`, `FileIndex` indexing helpers, `IndexAction`, logging/tracing, `ThreadsafeFS`, Clang `CompilerInvocation`, header search, language options, and tooling standard-library metadata.

## Integration Points
The returned `SymbolSlab` feeds the dynamic index with `SymbolOrigin::StdLib`. It reuses the open file's compiler invocation and filesystem so include paths, language standard, and target configuration match the user's project.

## Risks
The stdlib filter is heuristic because implementations use internal headers and platform-specific paths. The best-version protocol is atomic but admits a rare race where older results can be applied after newer ones if scheduling is unlucky. Bad compiler invocations or implicit PCH includes abort indexing.

## Test/Build Signals
Tests should cover umbrella generation, C vs C++ mode, missing stdlib detection, language-version upgrade behavior, filtering of transitively included non-stdlib symbols, and incomplete-index logging when diagnostics report uncompilable errors.
