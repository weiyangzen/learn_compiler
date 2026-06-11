# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/HeaderIncludes.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/HeaderIncludes.cpp`
Implements parsing and edit planning for inserting/removing `#include`/`#import` lines in source text. Key components are lexer setup (`createLangOpts`, `withLexer`), offset discovery (`getMinHeaderInsertionOffset`, `getMaxHeaderInsertionOffset`, module/header-guard detection), include parsing regex/token helpers, `IncludeCategoryManager` for priority/sort/main-header classification, and `HeaderIncludes::insert`/`remove`. It depends on Clang lexing/source-management plus include style configuration and the `Replacement` model; this is the central mutator used by include-fixing/refactoring tools. Main risks are heuristic parsing around raw lexing and regex line matching, limited module-declaration recognition, newline handling when appending includes, and assumptions that deletions do not conflict (`llvm_unreachable` on unexpected overlap).
