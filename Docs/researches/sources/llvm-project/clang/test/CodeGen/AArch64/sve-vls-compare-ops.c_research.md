# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-compare-ops.c

Source group: `group-005145-c571804d9776`
Grouped report: `Docs/researches/groups/group-005145-c571804d9776_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-compare-ops.c`

- Purpose: fixed-length SVE comparison coverage for equality and ordering across bool, integer, unsigned integer, and floating-point vectors.
- Important configuration: same `arm_sve_vector_bits(512)` typedef set and fixed `vscale=4` CodeGen run.
- Important symbols: `eq_*`, `neq_*`, `lt_*`, `leq_*`, `gt_*`, `geq_*`. Return types are generally fixed integer vectors or `fixed_bool_t`, not dedicated compare-mask wrapper types.
- Dependencies and lowering: comparisons produce `icmp`/`fcmp` results, then `sext` materializes all-ones/zero lane values. `fixed_bool_t` paths again bitcast through packed byte vectors. `f16` compares widen to `float`, compare there, then truncate sign-extended masks back to `i16`.
- Integration role: validates how Clang maps C comparison operators onto fixed-length SVE result representations, especially the mask materialization strategy used by this ABI.
- Risks/study notes: ordered FP predicates (`oeq`, `olt`, `ole`, `ogt`, `oge`) and `une` for `!=` make NaN behavior part of the contract here. The unsigned compare helpers returning signed fixed-int vector types may look odd, but the checks show the intent is lane-wise boolean masks encoded as `0`/`-1`, not unsigned arithmetic values.
