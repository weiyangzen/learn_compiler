# Research: sources/llvm-project/clang/test/Sema/PowerPC/ppc-pair-mma-types.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/ppc-pair-mma-types.c`
Purpose: parallel restriction suite for `__vector_quad` and `__vector_pair`, plus some builtin-argument type checks. Important symbols are typedefs `vq_t`/`vp_t`, illegal value uses in params/returns/globals/fields/operators, `__builtin_vsx_lxvp`/`stxvp`, and bad qualified-pointer calls to `__builtin_mma_disassemble_acc`. Role: ensures pair/quad MMA types are treated as special opaque machine values rather than general-purpose vectors.
