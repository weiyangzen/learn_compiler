# Research: sources/llvm-project/lldb/unittests/TestingSupport/Symbol/ClangTestUtils.h

## Purpose
This header provides compact helpers for constructing Clang AST types used by LLDB symbol and type-system unit tests.

## Important APIs/Data Structures
Functions include `getDeclarationName`, `createRecord`, and `createRecordWithField`. `TypeSystemClangHolder` owns a `TypeSystemClang`, and `SourceASTWithRecord` builds a source AST containing one record declaration with one field declaration.

## Control Flow
The helpers operate inline: create an identifier, create a record type under the translation unit, open and complete the tag definition, and add a field with a fixed bit width. `SourceASTWithRecord` wires these steps in its constructor and caches the derived `RecordDecl` and first `FieldDecl`.

## Dependencies
The file depends on Clang expression/parser utilities, `TypeSystemClang`, and `HostInfo` for the target triple.

## Integration Points
Tests for AST importing, Clang type handling, and symbol/type integration can create known record shapes without full debug-info parsing.

## Risks
The fixed field bit width and single-field shape are intentionally narrow. Consumers must ensure LLDB/Clang subsystem initialization, especially `HostInfo`, has happened.

## Test/Build Signals
Compilation failures indicate changes in `TypeSystemClang`, `ClangUtil`, or Clang declaration APIs.
