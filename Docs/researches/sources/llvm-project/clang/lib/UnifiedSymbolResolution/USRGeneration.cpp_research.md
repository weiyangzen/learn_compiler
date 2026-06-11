# Research: sources/llvm-project/clang/lib/UnifiedSymbolResolution/USRGeneration.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/UnifiedSymbolResolution/USRGeneration.cpp`
- Purpose: generates Unified Symbol Resolution strings for declarations, types, macros, Objective-C entities, and modules.
- Important symbols: `printLoc`, `GetExternalSourceContainer`, `USRGenerator` visitor methods (`VisitFunctionDecl`, `VisitTagDecl`, `VisitType`, `VisitTemplateArgument`, etc.), public APIs `generateUSRForDecl`, `generateUSRForMacro`, `generateUSRForType`, `generateUSRForObjC*`, `generateFullUSRForModule`.
- Dependencies/integration: depends on AST declaration/type hierarchies, `DeclVisitor`, `ODRHash`, `SourceManager`, ObjC metadata, and module/macro facilities; this file is the implementation core behind indexing-stable symbol identities.
- Risks/study notes: stability rules are subtle: local/non-exported symbols may include file/offsets, template/function USRs encode signature details, and some entities intentionally suppress output via `IgnoreResults`. Type mangling uses custom encodings plus substitution reuse, so it is worth tracing `VisitType` carefully.
