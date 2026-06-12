# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TypeHierarchyTests.cpp

## Purpose
This file tests clangd's type-hierarchy implementation. It validates finding record types at positions, computing parent and child type relationships, handling templates and dependent bases, lazy hierarchy resolution, preamble/index interaction, and LSP-style supertypes/subtypes requests.

## Important APIs/Data Structures
The tests exercise `findRecordTypeAt`, `typeParents`, `typeHierarchy`, `resolveTypeHierarchy`, `subTypes`, and standard request helpers for supertypes/subtypes. Important data structures include `TypeHierarchyItem`, `SymbolID`, `ParsedAST`, `TestTU`, `Annotations`, and matcher helpers for names, kinds, selection ranges, resolve IDs, unresolved parents, and unresolved children.

## Control Flow
Tests build annotated translation units, place carets or named ranges on classes, and invoke hierarchy functions against the AST and sometimes a generated index. Parent tests inspect immediate base classes; subtype tests inspect derived classes discovered from relations; lazy-resolution tests request bounded hierarchy depth and later resolve children or parents.

## Dependencies
The file depends on clangd AST, xrefs/type-hierarchy logic, `Annotations.h`, `Matchers.h`, `ParsedAST.h`, `TestFS.h`, `TestTU.h`, clang AST declaration classes, LLVM path helpers, and gtest/gmock.

## Integration Points
Type hierarchy bridges AST declarations, symbol IDs, relation data from the index, LSP range/kind conversion, and preamble/header parsing. These tests protect editor features for "show supertypes" and "show subtypes" across direct inheritance, multiple inheritance, templates, partial specialization, and dependent bases.

## Risks
Template specialization and dependent-base handling are fragile because AST canonical declarations and symbol IDs must line up with index relations. Exact range and hierarchy-depth expectations can break when AST traversal or LSP conversion changes. Lazy resolution can also regress if unresolved parent/child markers are populated too eagerly or too late.

## Test/Build Signals
Signals are all `FindRecordTypeAt`, `TypeParents`, `TypeHierarchy`, `Subtypes`, and `Standard` tests passing. Failures identify issues in position lookup, parent extraction, relation indexing, recursive depth handling, or LSP-facing hierarchy conversion.
