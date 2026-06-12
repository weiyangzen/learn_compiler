# Research: sources/llvm-project/lldb/unittests/Expression/ClangExpressionDeclMapTest.cpp

## Purpose
This file tests `ClangExpressionDeclMap` external visible declaration lookup, especially unknown identifiers and persistent declarations imported from LLDB's scratch AST into a target AST.

## Important APIs/Data Structures
`FakeClangExpressionDeclMap` derives from `ClangExpressionDeclMap`, owns a scratch `TypeSystemClangHolder`, overrides `GetPersistentDecl`, and exposes `AddPersistentDeclForTest`. `ClangExpressionDeclMapTest` owns `SubsystemRAII<FileSystem, HostInfo>`, a `ClangASTImporter`, the fake map, a target `TypeSystemClang`, and installs that target AST into the map. Lookup uses `NameSearchContext`.

## Control Flow
Setup creates the importer, fake declaration map, scratch AST, target AST, and installs the target context. `TestUnknownIdentifierLookup` builds a search context for `foo`, runs `FindExternalVisibleDecls`, and expects no declarations. `TestPersistentDeclLookup` creates a `$persistent_class` record in the scratch AST, registers it as persistent, searches from the target AST, and verifies one minimally imported `RecordDecl`.

## Dependencies
The file depends on Clang expression parser internals, `ClangUtil`, `TypeSystemClang`, Clang test utilities, FileSystem/HostInfo initialization, and GoogleTest.

## Integration Points
This directly covers expression evaluation's lookup bridge between persistent LLDB declarations and the AST used to parse or compile an expression. It exercises Clang AST import behavior through the declaration map path.

## Risks
The fake map bypasses many real target and symbol-context paths, so it focuses narrowly on persistent lookup rather than complete expression lookup. Persistent declarations must use `$` names and live in the scratch AST, which are invariants enforced by assertions.

## Test/Build Signals
Passing tests show unknown identifiers do not fabricate declarations and persistent scratch declarations can be found, imported to the target AST, and marked with external lexical storage as expected.
