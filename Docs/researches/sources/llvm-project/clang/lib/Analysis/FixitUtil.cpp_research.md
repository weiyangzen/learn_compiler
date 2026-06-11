# Research: sources/llvm-project/clang/lib/Analysis/FixitUtil.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/FixitUtil.cpp`
- Purpose: source-text extraction helpers used by analyses/fix-it generation, especially for variable declarators, pointee types, and expression text.
- Important symbols: `getPointeeTypeText()` extracts pointee spelling from pointer declarators using `TypeLoc`; `getPointee2TypeText()` does similar for references-to-pointers; `getBeginLocOfNestedIdentifier()`, `getVarDeclIdentifierLoc()`, and `getVarDeclIdentifierText()` recover identifier locations/text; `getRangeText()` and `getExprText()` are general literal-source helpers.
- Dependencies and integration: relies on `Lexer`, `SourceManager`, `LangOptions`, `TypeLoc`, qualifiers, and AST matcher support from the header side.
- Behavioral details: explicitly declines unsupported declarator spellings, macro-heavy cases, invalid locations, and `auto`-like missing `TypeLoc` detail; qualifier text may be returned separately because `TypeLoc` source ranges do not cover qualifiers cleanly.
- Risks: source extraction is fragile around macros, complex declarators, and implicit/rewritten types; `getPointee2TypeText()` dereferences the result of `getRangeText()` without rechecking optional validity at the end.
- Study notes: the main lesson is that fix-it text recovery is syntactic, not semantic; many “should work” C++ type spellings are intentionally refused to avoid producing bad edits.
