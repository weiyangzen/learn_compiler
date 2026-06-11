# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addp.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addp.c`
- Purpose: Tests pairwise add intrinsics `svaddp*` for integer and floating-point types under predicate policies `_m` and `_x`.
- Important symbols/config: Integer `i8` uses full `svbool_t` directly; wider integer and FP types convert predicates with `convert.from.svbool`. Checks integer `llvm.aarch64.sve.addp.*` and FP `llvm.aarch64.sve.faddp.*`.
- Dependencies/integration/risks/study notes: Good study file for predicate width adaptation across element sizes. As in `adalp`, `_m` and `_x` lower identically here, so semantic differences are not visible in this IR-level test.
