# Research: sources/llvm-project/clang/include/clang/Analysis/Support/FixitUtil.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Support/FixitUtil.h`
- Purpose: declares source-text extraction helpers used when building fix-it hints from AST nodes and declarator structure.
- Important symbols: `getPointeeTypeText`, `getPointee2TypeText`, `getRangeText`, `getVarDeclIdentifierText`, `getExprText`, `getPastLoc`, and identifier/nested-name location helpers; APIs return `std::optional` to signal source-unrecoverable cases.
- Dependencies/integration: depends on AST decl/expr nodes, `SourceManager`, `LangOptions`, and `Lexer::getLocForEndOfToken`; used by analysis/fix-it producers that need source-preserving rewrites instead of type pretty-printing. Risks/study notes: comments explicitly call out `TypeLoc` qualifier gaps, so callers must handle split qualifier reconstruction and invalid macro/range cases carefully.
