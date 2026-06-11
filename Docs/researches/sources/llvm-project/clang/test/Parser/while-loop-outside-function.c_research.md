# Research: sources/llvm-project/clang/test/Parser/while-loop-outside-function.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/while-loop-outside-function.c`
- Purpose: rejects `while` statements at file scope in C.
- Key details: tests braced, unbraced, and semicolon-only forms, plus confirms `while` works inside a real function and that an unrelated conflicting function declaration still diagnoses separately.
- Integration/risk/study notes: top-level statement rejection and recovery.
