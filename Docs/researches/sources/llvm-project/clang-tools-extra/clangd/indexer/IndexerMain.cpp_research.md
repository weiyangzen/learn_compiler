# Research: sources/llvm-project/clang-tools-extra/clangd/indexer/IndexerMain.cpp

## Purpose
This file implements `clangd-indexer`, a batch tool that gathers symbols, references, and relations from source files and writes a clangd index artifact.

## Important APIs/Data Structures
Global options include output `Format` and `QueryDriverGlobs`. `IndexActionFactory` subclasses `tooling::FrontendActionFactory`, creates static indexing actions, stores merged `SymbolSlab::Builder`, `RefSlab::Builder`, `RelationSlab::Builder`, and a deduplication `StringSet` of files guarded by mutexes. `IndexFileIn`/`IndexFileOut` carry collected data to serialization.

## Control Flow
`main` creates a clang tooling executor from command-line args, configures a `CommandMangler` and optional system include extractor, then executes `IndexActionFactory` with an arguments adjuster. Each frontend action counts references and filters duplicate files by canonical path. Action callbacks merge symbols, deduplicate refs, and insert relations under locks. The factory destructor moves builders into the output `IndexFileIn`, and `main` serializes it to stdout in the chosen format.

## Dependencies
The file depends on clang tooling execution, compiler invocation handling, clangd compile command mangling, static index action creation, symbol merging, slabs, serialization, and logging.

## Integration Points
The produced index files can be loaded by `loadIndex`, Dex, `dexp`, and `clangd-index-server`. The tool honors compile command discovery and query-driver behavior shared with clangd.

## Risks
Results are emitted from the factory destructor because the executor owns the factory, which is awkward and easy to break if ownership changes. `Result.Sources` is explicitly not handled. File deduplication can skip repeated canonical paths across translation units, which is intended for headers but affects coverage. Errors are logged but the tool still emits collected data.

## Test/Build Signals
Tests should cover RIFF/YAML output, all-TU executor use, file-list use, query-driver extraction, symbol merge conflicts, ref deduplication, relation collection, duplicate file filtering, and behavior when executor returns an error.
