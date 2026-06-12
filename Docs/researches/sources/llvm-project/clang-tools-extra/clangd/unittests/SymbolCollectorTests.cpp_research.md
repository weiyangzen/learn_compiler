# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SymbolCollectorTests.cpp

## Purpose
This file is the main unit-test coverage for clangd's `SymbolCollector`. It validates which declarations become index symbols, how symbol metadata is populated, how references and relations are collected, and how headers, macros, Objective-C declarations, documentation, snippets, reserved names, URI schemes, and malformed source locations affect indexing.

## Important APIs/Data Structures
The tests exercise `SymbolCollector`, `SymbolCollector::Options`, `SymbolSlab`, `RefSlab`, `RelationSlab`, `Symbol`, `Ref`, `Relation`, `SymbolID`, `SymbolLocation`, and `URI`. Test scaffolding includes `ShouldCollectSymbolTest`, `SymbolCollectorTest`, and `SymbolIndexActionFactory`, plus many gmock matchers for names, kinds, declaration/definition ranges, include headers, reference counts, symbol flags, spelling, and override relations.

## Control Flow
Most tests build an in-memory translation unit with `TestTU`, `TestFS`, or the custom indexing action, run the collector over main and header code, then inspect produced slabs. The control flow repeatedly configures collector options, supplies files and compile arguments, collects symbols/refs/relations, and asserts that specific declarations are included, excluded, or annotated with the expected metadata.

## Dependencies
The file depends on local clangd test helpers `Annotations.h`, `TestFS.h`, `TestTU.h`, and `URI.h`; clangd indexing code in `index/SymbolCollector.h`; include-cleaner recording; clang frontend/indexing/tooling APIs; LLVM virtual filesystem and buffers; and gtest/gmock.

## Integration Points
These tests connect clangd's index-building layer to AST parsing, source-manager locations, URI construction, include-header canonicalization, Objective-C indexing, macro indexing, documentation extraction, relation collection, and code-completion metadata. Failures usually indicate changes in the contract between clang's indexing callbacks and clangd's persistent symbol model.

## Risks
The file is broad and sensitive to AST/indexing behavior, source-location normalization, URI scheme behavior, Objective-C availability, and C++ language feature handling. Tests that assert exact ranges, include-header choices, or reference counts can become brittle when parser recovery, macro expansion, standard-library header mapping, or collector heuristics change.

## Test/Build Signals
Build signals are compilation into the clangd unit-test target with gtest/gmock and clang tooling libraries. Runtime signals are the `ShouldCollectSymbolTest.*` and `SymbolCollectorTest.*` cases passing, especially coverage for symbols, refs, relations, documentation, macros, URI schemes, Objective-C entities, and edge cases such as bad UTF-8 or invalid source locations.
