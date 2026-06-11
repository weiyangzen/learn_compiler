# Research: sources/llvm-project/clang/test/CodeGen/misaligned-param.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/misaligned-param.c`
Purpose: verifies that misaligned by-value struct parameters are copied into aligned temporaries before use. `foo` takes two `struct s` values and passes aligned addresses to `bar`; checks require `alloca ... align 16` plus `memcpy`. Integration role is prologue IRGen for misaligned aggregates; risk is direct use of underaligned stack parameters.
