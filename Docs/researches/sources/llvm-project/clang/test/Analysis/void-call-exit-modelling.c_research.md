# Research: sources/llvm-project/clang/test/Analysis/void-call-exit-modelling.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/void-call-exit-modelling.c`
- `Purpose:` Leak-path-note regression for loops that break out of an otherwise infinite construct.
- `Key symbols/config:` `inf_loop_break_callee`, `inf_loop_break_caller`, and `inf_loop_break_top` allocate memory, enter `while (1)`, then `break`.
- `Dependencies/integration:` Uses `core,unix.Malloc` with text output to check path notes around loop exits.
- `Risks/study notes:` The study point is exit modeling and note sequencing, not allocation correctness.
