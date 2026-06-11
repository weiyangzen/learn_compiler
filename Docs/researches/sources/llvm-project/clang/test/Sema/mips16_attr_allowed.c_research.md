# Research: sources/llvm-project/clang/test/Sema/mips16_attr_allowed.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mips16_attr_allowed.c`
- Purpose: checks accepted use and misuse of `mips16` / `nomips16` on MIPS targets.
- Key symbols: declarations/definitions with both attributes, bad argument-count examples, and invalid application to variables `a`/`b`.
- Integration/risk/study: centered on attribute subject and arity validation, not codegen.
