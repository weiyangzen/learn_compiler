# Research: sources/llvm-project/clang/lib/AST/ExternalASTMerger.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/ExternalASTMerger.cpp`
- Purpose: implements `ExternalASTMerger`, which presents multiple external ASTs as one logical source of declarations and definitions.
- Important symbols: helper `Source<T>`, `Candidate`, `CanonicalizeDC`, `LookupSameContext`, `LazyASTImporter`, `ExternalASTMerger::ForEachMatchingDC`, `CompleteType`, `CanComplete`, `MaybeRecordOrigin`, `ForceRecordOrigin`, `FindExternalVisibleDeclsByName`, and `FindExternalLexicalDecls`.
- Core behavior: `LazyASTImporter` wraps `ASTImporter` with minimal import, reverse-name importing, origin tracking, and special delegation logic for temporary AST sources to avoid completing declarations from ephemeral contexts.
- Dependencies: built on `ASTImporter`, `ASTImporterSharedState`, `DeclContext` lookup, origin maps in `ExternalASTMerger`, and declaration subclasses such as `TagDecl`, `NamespaceDecl`, `ObjCContainerDecl`, and template decls.
- Integration role: this is the concrete bridge used when Clang needs lazy visible/lexical lookup or type completion across multiple ASTContext/FileManager pairs, keeping imported `DeclContext`s marked with external storage flags so later lookups re-enter the merger.
- Risks: lookup matching is heuristic when names are ambiguous; unsupported or multi-result context matches intentionally return null to force origin recording; many import errors are consumed rather than surfaced, which preserves progress but can hide failures; correctness depends heavily on `Origins` being maintained.
- Study notes: the temporary-source import shortcut is the most subtle path here; also note the explicit import of template specializations after importing a template declaration so lookup results become usable.
