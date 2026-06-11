# Research: sources/llvm-project/clang/tools/libclang/CIndexUSRs.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexUSRs.cpp`
- Purpose: implements generation and construction of USRs (Unified Symbol Resolution strings) for declarations and selected Objective-C entities.
- Important symbols: `extractUSRSuffix`, `cxcursor::getDeclCursorUSR`, `clang_getCursorUSR`, and the `clang_constructUSR_ObjC*` helpers.
- Dependencies: `USRGeneration.h`, preprocessing record support for macros, `CXString` TU-backed buffers, `ASTUnit`/`SourceManager` for macro USRs.
- Integration role: provides stable symbol identity strings used across indexing, symbol graphs, and cross-reference features.
- Risks: declaration and macro paths use TU-managed string buffers, so lifetime depends on libclang string handling; only a subset of entity kinds have manual constructor helpers; `extractUSRSuffix` assumes `"c:"`-prefixed USRs for composition.
- Study notes: compare `clang_getCursorUSR` with `CXIndexDataConsumer::getEntityInfo`, which also uses `getDeclCursorUSR`; both rely on the same normalization point.
