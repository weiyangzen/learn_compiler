# Research: sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR19102.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR19102.cpp`
Leak-checker regression for constructor-call `new` expressions. It verifies which `new A2(...)` temporaries warn immediately versus cases where constructor arguments (`ps`, `*ps`, `&ps`) are treated as consuming/escaping raw memory, plus ordinary assigned allocations that should still leak. Important symbols are constructor overload variety and the distinction between immediate temporary consumption and retained pointer variables.
