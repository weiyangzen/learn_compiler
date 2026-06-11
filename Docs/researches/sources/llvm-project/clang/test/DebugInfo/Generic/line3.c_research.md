# Research: sources/llvm-project/clang/test/DebugInfo/Generic/line3.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/line3.c`
Purpose: verifies the function `ret void` gets the line of the explicit `return;`, not trailing blank lines or the closing brace. Key symbol is `func`. Integration is epilogue line selection; risk is whitespace-sensitive regressions.
