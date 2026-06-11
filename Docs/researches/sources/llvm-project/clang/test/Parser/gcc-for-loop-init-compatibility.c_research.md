# Research: sources/llvm-project/clang/test/Parser/gcc-for-loop-init-compatibility.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/gcc-for-loop-init-compatibility.c`
- Purpose: compatibility warning for declarations in `for` loop initializers before C99.
- Key details: same source is run as C89, GNU89, and C99; only non-C99 modes warn that GCC disallows the construct before C99.
- Integration/risk/study notes: language-mode-sensitive parser diagnostic.
