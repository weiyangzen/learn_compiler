# Research: sources/llvm-project/clang/tools/clang-extdef-mapping/ClangExtDefMapGen.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-extdef-mapping/ClangExtDefMapGen.cpp`
Purpose: scans source files or serialized `.ast` files and emits a CrossTU index mapping lookup names to defining files. Important symbols/config: `MapExtDefNamesConsumer`, recursive `handleDecl`, `addIfInMain`, `HandleAST`, `HandleFiles`, and `CrossTranslationUnitContext::getLookupName`; only main-file external/visible definitions are indexed. Dependencies/integration: uses normal `ClangTool` flows for sources and `ASTUnit::LoadFromASTFile` for precompiled ASTs, then serializes results with `createCrossTUIndexString`. Risks/study notes: global reused `CompilerInstance`/diagnostics state is intentionally sticky; output flushes from the consumer destructor; linkage filtering is central to correctness, so `Linkage` handling and `shouldImport(VD, Ctx)` are the key study points.
