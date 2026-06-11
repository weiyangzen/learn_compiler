# Research: sources/llvm-project/clang/test/CodeGen/mrecord-mcount.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mrecord-mcount.c`
Purpose: same shape as `mnop-mcount.c`, but for `-mrecord-mcount`. It validates required pairing with `-mfentry`, attribute placement on instrumented functions, and exclusion from `no_instrument_function`. Risk is wrong option gating or attribute emission.
