# Research: sources/llvm-project/clang/tools/libclang/CXCursor.h

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CXCursor.h`
- Purpose: declares cursor construction/unpacking helpers and internal cursor utilities.
- Important symbols: all `MakeCXCursor*`/`getCursor*` declarations, `MacroExpansionCursor`, overridden-cursor pool APIs, selector helpers, `getTypeRefCursor`, `getDeclCursorUSR`, `isFirstInDeclGroup`.
- Dependencies: public `clang-c/Index.h`, `SourceLocation`, `PointerUnion`, forward declarations for the AST types encoded in cursor payloads.
- Integration role: defines the internal contract shared by libclang implementation files for how `CXCursor` represents AST and preprocessing entities.
- Risks: because the ABI handle is opaque to clients but not to libclang internals, source-level misuse of these helpers can corrupt cross-file assumptions without compiler help.
- Study notes: read alongside `CXCursor.cpp`; the header shows the breadth of cursor kinds libclang treats as first-class references.
