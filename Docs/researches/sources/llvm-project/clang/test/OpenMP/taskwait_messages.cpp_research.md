# Research: sources/llvm-project/clang/test/OpenMP/taskwait_messages.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskwait_messages.cpp`
- Purpose: OpenMP 4.5 diagnostic coverage for illegal `taskwait` clauses and placement rules.
- Important symbols/config: template `tmain<T>` and `main` test rejection of `allocate`, `depend`, and `untied`, warning on unknown trailing tokens, and repeated “cannot be an immediate substatement” errors under `if`, `while`, `do`, `switch/case`, `for`, and labels.
- Integration/risk/study notes: this is parser/semantic policy coverage rather than runtime behavior; the repeated control-flow forms make it a compact reference for statement-association constraints on stand-alone directives.
