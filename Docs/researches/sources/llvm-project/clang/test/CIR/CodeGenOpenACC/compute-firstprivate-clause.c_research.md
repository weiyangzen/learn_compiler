# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.c

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.c`
- Purpose: C-language regression test for `firstprivate` lowering, especially recipe generation for scalars, structs without copy constructors, and bounded array sections.
- Important configuration: same x86_64 CIR OpenACC pipeline; `FileCheck` validates full recipe bodies and region uses.
- Important symbols: `struct NoCopyConstruct`, generated `acc.firstprivate.recipe` ops for `int`, `float`, `NoCopyConstruct`, and bounded arrays of each; function `acc_compute`.
- Dependencies and integration role: exercises CIR support for firstprivate recipes with `acc.data_bounds_ty`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.ptr_stride`, and loop-based element copying inside recipe `copy` blocks.
- Coverage highlights: scalar `firstprivate`, struct `firstprivate`, array-element and array-section `firstprivate`, and multi-variable regions combining different recipe kinds.
- Risks: array recipe checks are very structural and depend on exact loop shape, iterator type (`!u64i`), and conversion patterns. Any loop-lowering cleanup could require broad updates.
- Study notes: bounded-array recipes are the key artifact here. Instead of cloning whole arrays blindly, CIR recipes carry bounds operands and emit explicit elementwise copies over the computed lower/upper range.
