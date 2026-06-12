# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/IncludeFixer.h

## Purpose
Declares the include-fixer public implementation API: a tool action factory, replacement construction helper, and sema source that discovers missing includes.

## Important APIs/Data Structures
Public types are `IncludeFixerActionFactory`, `createIncludeFixerReplacements`, and `IncludeFixerSemaSource`. The sema source stores a compiler instance pointer, `SymbolIndexManager`, query symbol info, matched symbols, file path, include minimization flag, and diagnostic generation flag.

## Control Flow
Clients run the action factory on compiler invocations to collect contexts. They then call `createIncludeFixerReplacements` with file contents and a context to insert includes and qualifiers. The sema source hooks into `MaybeDiagnoseMissingCompleteType` and `CorrectTypo`.

## Dependencies
Depends on `IncludeFixerContext.h`, `SymbolIndexManager.h`, Clang format, sema external source, tooling replacements/tooling, and standard memory/vector.

## Integration Points
This is the main header for the clang-include-fixer tool/plugin. It bridges compiler callbacks to symbol index lookup and replacement generation.

## Risks
`IncludeFixerSemaSource` owns raw compiler state via a non-owning pointer that must be set before callbacks. The action factory stores references to external manager/context vectors, so callers must keep them alive for the tool run.

## Test/Build Signals
Compile tests should verify tool/plugin consumers can include this header. Behavioral tests should instantiate the action factory with mock/in-memory indexes and inspect generated contexts/replacements.
