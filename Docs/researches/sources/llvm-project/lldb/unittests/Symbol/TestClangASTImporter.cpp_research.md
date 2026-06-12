# Research: sources/llvm-project/lldb/unittests/Symbol/TestClangASTImporter.cpp

## Purpose
This file tests LLDB's `ClangASTImporter`, especially how declarations and types move between Clang AST contexts while preserving origins, metadata, and record-layout information. It focuses on TagDecl/record scenarios that are central to debug-info type import.

## Important APIs/Data Structures
Important APIs include `ClangASTImporter::CanImport`, `Import`, `CopyDecl`, `CopyType`, `DeportDecl`, `DeportType`, `CompleteTagDeclWithOrigin`, `GetDeclOrigin`, `GetDeclMetadata`, `SetRecordLayout`, and `LayoutRecordType`. Test data comes from `clang_utils::SourceASTWithRecord` and `TypeSystemClangHolder`. Core structures include `CompilerType`, `clang::TagDecl`, `clang::CXXRecordDecl`, `clang::FieldDecl`, `ClangASTImporter::DeclOrigin`, and `ClangASTImporter::LayoutInfo`.

## Control Flow
The fixture initializes file-system and host subsystems. Early tests reject invalid `CompilerType` values. Copy tests import record declarations/types into a target `TypeSystemClang` and assert that the imported declaration has the same qualified name, external lexical storage, and an origin pointing to the source AST. Completion tests import a forward declaration and complete it from a different origin definition. Deport tests verify full copies that do not maintain origin-map entries. Metadata tests set user IDs on source declarations before, during, or after import and verify that imported declarations observe the metadata. Layout tests register synthetic bit size, alignment, and field offsets and then retrieve them directly or through an imported origin.

## Dependencies
The file depends on Clang AST declarations, `Plugins/ExpressionParser/Clang`, `Plugins/SymbolFile/DWARF/DWARFASTParserClang`, `Plugins/TypeSystem/Clang`, and `TestingSupport/Symbol/ClangTestUtils`. It also depends on LLDB `Declaration`, `FileSystem`, and `HostInfo` support.

## Integration Points
The importer is a bridge between DWARF-derived type systems, expression parser ASTs, and target scratch ASTs. The tests verify contracts used when LLDB minimally imports declarations, completes them later from debug info, propagates metadata used by symbol parsing, and asks DWARF parser importers for record layout.

## Risks
AST importing depends on Clang internal declaration state such as external lexical storage and record completeness. Layout propagation through origins is easy to regress if importer ownership or origin lookup rules change. Metadata-after-copy behavior is subtle because imported declarations need to reflect source metadata set after the initial import.

## Test/Build Signals
Passing tests show that invalid types are safely rejected, copied imports retain origin and metadata, deported imports are independent complete copies, forward declarations can be completed from another origin, and record-layout callbacks return expected bit sizes and offsets.
