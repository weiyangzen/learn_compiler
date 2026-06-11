# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-longdouble.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-longdouble.c`
Purpose: Compare `long double` and `long double _Complex` ABI/varargs behavior on Android x86_64 (`fp128`) versus GNU x86_64 (`x86_fp80`). Important symbols/config: globals `dataLD/dataLDC`, `TestLD/TestLDC`, `TestGetVar*`, `TestPassVar*`. Dependencies/integration: checks storage types, function signatures, vararg passing/extraction branches, and complex aggregate passing. Risks/study notes: concise cross-target ABI study; especially useful for understanding that Android promotes x86_64 long double to IEEE quad.
