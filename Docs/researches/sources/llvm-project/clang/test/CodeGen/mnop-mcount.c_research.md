# Research: sources/llvm-project/clang/test/CodeGen/mnop-mcount.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mnop-mcount.c`
Purpose: checks `-mnop-mcount` option validation and function attribute emission on `s390x`. `foo` should get `"mnop-mcount"` only when combined with `-pg -mfentry`; `no_instrument` must stay clean because of `no_instrument_function`. Integration role is driver/frontend option plumbing into IR attributes; risk is invalid flag acceptance or instrumentation leaking to excluded functions.
