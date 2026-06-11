# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-async-clause.c

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-async-clause.c`
Purpose: C-mode semantic test for `async` on combined constructs. It checks bare `async`, integer expressions, negative constants, invalid extra arguments, non-bool-convertible expressions, incomplete dereference, enum acceptance, duplicate clauses, and invalid use on plain `loop`. Integration role: validates clause parsing and integer-type requirements in C. Risk/study note: because C allows fewer user-defined conversions than C++, this file is the simpler baseline for async expression typing.
