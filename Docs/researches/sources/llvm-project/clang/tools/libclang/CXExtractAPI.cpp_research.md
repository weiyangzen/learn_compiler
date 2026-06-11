# Research: sources/llvm-project/clang/tools/libclang/CXExtractAPI.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CXExtractAPI.cpp`
- Purpose: adds libclang APIs for building an `APISet` and generating symbol graph JSON for a USR or cursor.
- Important symbols: `LibClangExtractAPIVisitor`, `WalkupFromMostDerivedType`, `GenerateCXStringFromSymbolGraphData`, `clang_createAPISet`, `clang_getSymbolGraphForUSR`, `clang_getSymbolGraphForCursor`.
- Dependencies: ExtractAPI subsystem (`APISet`, `ExtractAPIVisitor`, `SymbolGraphSerializer`), AST declarations, target info, USR generation, LLVM JSON formatting.
- Integration role: gives C clients a path from TU/cursor identity to ExtractAPI symbol graph output, including ObjC implementation-only methods by explicitly visiting implementations.
- Risks: cursor-based path builds a temporary `APISet` and only walks the canonical decl plus declaration fragments, so missing dependent declarations would affect output completeness; JSON is serialized to a single duplicated string.
- Study notes: the custom visitor’s `VisitObjCImplementationDecl` is the main libclang-specific behavior beyond standard ExtractAPI traversal.
