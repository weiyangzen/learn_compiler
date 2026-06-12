# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestWorkspace.cpp

## Purpose
This file implements `TestWorkspace`, a small helper for building multi-file clangd test workspaces. It tracks input files, builds ASTs for opened files, and creates an aggregate symbol index over workspace files.

## Important APIs/Data Structures
Implemented methods are `TestWorkspace::index`, `openFile`, and `addInput`. Important data structures include `TestWorkspace::SourceFile`, `TestTU`, `ParsedAST`, `SymbolSlab`, `RefSlab`, and `MemIndex`.

## Control Flow
Tests add named inputs with code and optional header state. `openFile()` converts one input into a `TestTU` and builds its AST. `index()` iterates over workspace inputs, builds per-file `TestTU` indexes or symbol/ref slabs, merges them, and returns a `MemIndex`.

## Dependencies
It depends on `TestWorkspace.h`, `TestTU.h`, `index/MemIndex.h`, and standard memory/optional utilities. It uses the same parser/indexing path as `TestTU`.

## Integration Points
The helper supports tests that need multiple files and an index representing the workspace rather than a single translation unit. It integrates single-file `TestTU` behavior with clangd's global symbol-index interfaces.

## Risks
Workspace indexing here is a simplified model and may not capture all production background-index behavior. Duplicate symbols, per-file header choices, and missing inputs can produce results that differ from real project indexing.

## Test/Build Signals
Signals are successful compilation and downstream tests being able to open files and query the workspace index. Runtime failures usually indicate missing inputs, parse failures, or changed `MemIndex` construction semantics.
