# Research: sources/llvm-project/clang/test/CodeGen/CSKY/csky-abi.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-abi.c`
- Purpose: CSKY ABI coverage shared by soft-float and hard-float-ABI cases where IR is expected to match. It exercises scalar extension, empty aggregates, register coercions for small/large structs, vector passing, stack-placement edge cases, and varargs lowering.
- Important symbols/integration: many `f_scalar_*`, `f_agg_*`, `f_vec_large_v16i8*`, `f_scalar_stack_*`, and `f_va_*` functions; dependencies are `<stdint.h>`, `<stddef.h>`, `llvm.va_start/end`, and `llvm.memcpy` for aggregate varargs. Risk: this file is dense and ABI-sensitive; seemingly small layout/coercion changes can break many checks, especially around `long double`/`double` handling and by-value aggregate varargs.
