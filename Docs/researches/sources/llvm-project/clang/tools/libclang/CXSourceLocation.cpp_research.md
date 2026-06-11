# Research: sources/llvm-project/clang/tools/libclang/CXSourceLocation.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXSourceLocation.cpp`
- Purpose: implements the C API for creating, comparing, decoding, and querying `CXSourceLocation`/`CXSourceRange`.
- Important symbols/config: `isASTUnitSourceLocation` distinguishes normal AST-backed locations from persistent loaded-diagnostic locations using bit tagging; `clang_getRange*` and the location query functions (`Expansion`, `Presumed`, `Spelling`, `File`) special-case loaded diagnostics; `clang_getLocation*` maps TU/file/line-offset input via `ASTUnit`.
- Dependencies/integration/risk: depends on `CXLoadedDiagnostic`, `CXFile`, `CXTranslationUnit`, `SourceManager`, and logging helpers; integrates with most libclang APIs that expose source coordinates. Risks are ABI fragility around raw pointer/bit encodings and assumptions that `ptr_data[0]` is a `SourceManager*` for AST-backed locations.
