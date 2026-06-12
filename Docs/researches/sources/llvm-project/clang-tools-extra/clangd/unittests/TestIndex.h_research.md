# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestIndex.h

## Purpose
This header declares clangd unit-test helpers for synthetic index symbols and simple symbol-index queries. It is a compact fixture API for tests that need symbol data without parsing source files.

## Important APIs/Data Structures
The API declares symbol factory functions for C++, macro, namespace, concept, and Objective-C symbols; slab generation helpers; `getQualifiedName`; and `match`/`lookup` query helpers. It exposes `Symbol`, `SymbolSlab`, `SymbolIndex`, `FuzzyFindRequest`, `LookupRequest`, and `index::SymbolKind` through its signatures.

## Control Flow
As a header, it defines no main execution path. Tests call factory functions to create symbols, insert them into indexes, then call query helpers to observe index results.

## Dependencies
It depends on clangd's `index/Index.h`, `llvm::StringRef`, and standard strings/vectors. The implementation lives in `TestIndex.cpp`.

## Integration Points
The header is shared by many clangd unit tests that need deterministic symbol fixtures for completion, ranking, references, workspace index, or scheduler tests. It keeps those tests from duplicating verbose `Symbol` initialization.

## Risks
The header is coupled to the shape of clangd's public index data structures. Adding mandatory symbol fields or changing request APIs will require coordinated updates here and in every test that uses these helpers.

## Test/Build Signals
Compilation of tests including `TestIndex.h` is the main build signal. Runtime confidence comes from downstream index tests using the helpers to match and look up expected qualified names.
