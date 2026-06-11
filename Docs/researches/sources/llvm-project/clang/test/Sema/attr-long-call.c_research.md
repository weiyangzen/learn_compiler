# Research: sources/llvm-project/clang/test/Sema/attr-long-call.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-long-call.c`
Purpose: MIPS call-model attribute test for `long_call`, `short_call`, `far`, and `near`. Important cases cover wrong arity, wrong-subject warnings, accepted standalone uses, compatible synonym pairs (`long_call`+`far`, `short_call`+`near`), and incompatible pair errors (`far` vs `near`, `short_call` vs `long_call`). Integration role: protects target-specific call lowering attributes and their conflict table. Study note: `far/near` are treated as aliases in this target context.
