# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestIndex.cpp

## Purpose
This file implements test helpers for constructing and querying clangd index symbols. It creates synthetic `Symbol` objects of various kinds and provides simple wrappers for fuzzy-find and lookup results.

## Important APIs/Data Structures
Implemented helpers include `symbol`, `sym`, `func`, `cls`, `enm`, `enmConstant`, `var`, `ns`, `conceptSym`, `macro`, Objective-C symbol constructors, `generateSymbols`, `generateNumSymbols`, `getQualifiedName`, `match`, and `lookup`. Data structures include `Symbol`, `SymbolID`, `SymbolSlab`, `FuzzyFindRequest`, and `LookupRequest`.

## Control Flow
Symbol constructors fill common fields such as QName-derived scope/name, kind, signature, completion snippet, documentation, include headers, and IDs. Generation helpers insert symbols into a slab builder. Query helpers invoke `SymbolIndex` callbacks and collect qualified names into vectors.

## Dependencies
It depends on `TestIndex.h`, clangd index interfaces, symbol IDs, and LLVM string utilities. It is intentionally independent of AST parsing; it builds synthetic index data directly.

## Integration Points
These helpers are used by clangd tests for completion, cross-reference, ranking, workspace, and index behavior where constructing full AST-derived symbols would be unnecessary. They provide stable fixtures for `MemIndex` and other `SymbolIndex` implementations.

## Risks
Synthetic symbols can drift from real collector output if fields or defaults change. Tests using these helpers may miss bugs in AST-derived metadata, and exact QName splitting must stay aligned with clangd's scope/name conventions.

## Test/Build Signals
Signals are successful compilation against current index APIs and passing tests that use generated symbols for fuzzy find and lookup. Failures often indicate changed `Symbol` fields, slab builder semantics, or request callback signatures.
