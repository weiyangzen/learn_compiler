# Research: sources/llvm-project/clang/test/Sema/no-builtin.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/no-builtin.cpp`
- Purpose: validates `no_builtin` attribute syntax, composition rules, subject restrictions, and “definitions only” policy.
- Key symbols: wildcard versus named forms, invalid builtin name, variable misuse, defaulted/deleted member functions, aliasing function.
- Integration/risk/study: important constraint is that bare `no_builtin` cannot compose with named forms, and declarations without definitions are rejected.
