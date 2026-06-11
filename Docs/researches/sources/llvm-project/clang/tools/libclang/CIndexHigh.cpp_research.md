# Research: sources/llvm-project/clang/tools/libclang/CIndexHigh.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexHigh.cpp`
- Purpose: implements higher-level search APIs such as “find references in file” and “find includes in file”.
- Important symbols: `getTopOverriddenMethods`, `FindFileIdRefVisitData`, `getFileSpellingLoc`, `findFileIdRefVisit`, `findMacroRefsInFile`, `findIncludesInFile`, `clang_findReferencesInFile`, `clang_findIncludesInFile`.
- Dependencies: `CursorVisitor`, `CXCursor` helpers, `ASTUnit`, `SourceManager`, Objective-C/C++ method override queries, preprocessing cursors.
- Integration role: walks AST/preprocessor regions constrained to a file and normalizes semantic identity for constructors, ObjC impl/interface pairs, and overridden methods so UI clients can highlight semantically-related occurrences.
- Risks: macro handling is conservative and explicitly skips macro-definition hits with uncertain expansion identity; selector-identifier handling for Objective-C is subtle; reference matching is semantic, not purely textual, so cursor construction details matter.
- Study notes: `getCanonical` here is domain-specific, not just AST canonical decl; the key flow is reference cursor normalization -> file-region visitor -> callback with translated source ranges.
