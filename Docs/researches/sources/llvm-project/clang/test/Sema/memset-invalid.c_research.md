# Research: sources/llvm-project/clang/test/Sema/memset-invalid.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/memset-invalid.c`
- Purpose: checks builtin-library redeclaration diagnostics for `memset`.
- Key symbols: incorrect declaration `char memset(void);`, call site `return memset();`.
- Integration/risk/study: tied to Clang’s libc builtin signature table; useful when tracing how builtin declarations coexist with user prototypes.
