# Research: sources/llvm-project/clang/test/CodeGen/nomathbuiltin.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nomathbuiltin.c`
Purpose: confirms `-fno-math-builtin` prevents folding `pow` to a builtin/intrinsic form.  
Important symbols/configuration: external `pow`, `foo`, and a single call check.  
Dependencies/integration: frontend library-call recognition.  
Risks/study notes: intentionally tiny; only guards declaration-to-call preservation.
