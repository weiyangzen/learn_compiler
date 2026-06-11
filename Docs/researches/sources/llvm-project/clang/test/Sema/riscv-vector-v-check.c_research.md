# Research: sources/llvm-project/clang/test/Sema/riscv-vector-v-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-vector-v-check.c`
Negative feature test for a large set of RVV arithmetic intrinsics when only `zve64x` is enabled and full `v` is missing. Each call from `<riscv_vector.h>` should diagnose “builtin requires … v”. This isolates builtin feature requirements from mere type availability.
