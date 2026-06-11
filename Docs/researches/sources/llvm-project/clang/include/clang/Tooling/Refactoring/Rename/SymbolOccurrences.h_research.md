# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/SymbolOccurrences.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/SymbolOccurrences.h`
- Defines renameable source occurrences as one or more `SourceRange`s plus an occurrence kind.
- Only `MatchingSymbol` is exposed here; the constructor stores either a single inline range or a heap array for multiple ranges, supporting constructs like Objective-C selectors.
- Risk note: comments explicitly acknowledge macro-argument renames can over-rename semantically distinct expansions.
