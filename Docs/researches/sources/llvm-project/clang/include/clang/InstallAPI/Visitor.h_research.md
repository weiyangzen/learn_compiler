# Research: sources/llvm-project/clang/include/clang/InstallAPI/Visitor.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/Visitor.h`
- Purpose: AST consumer/visitor that extracts externally visible API records for InstallAPI.
- Important symbols: `InstallAPIVisitor` derives from both `ASTConsumer` and `RecursiveASTVisitor`; visits vars, functions, ObjC interfaces/categories, and C++ records; owns an `ItaniumMangleContext` and target data-layout string; helper methods compute mangled names, vtables, RTTI, thunks, ctor/dtor names, and header access.
- Dependencies/integration/risk/study notes: this is the semantic extraction engine feeding `FrontendRecordsSlice` and verifier state. Mangling and access-level decisions are ABI-sensitive, so this header marks a major correctness hotspot for TextAPI generation.
