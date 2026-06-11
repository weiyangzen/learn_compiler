# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfw.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfw.c`
- Purpose: checks word prefetch (`svprfw`) lowering, including immediate policies, `vnum`, and gather/index addressing.
- Important symbols/config: same `MODE_ATTR` and optional overloaded-name coverage as the other prefetch files.
- Dependencies/integration: mask conversion goes to `<vscale x 4 x i1>`; `svprfw_vnum` uses a `<vscale x 4 x i32>` GEP; `*_base_index` variants shift the scalar index by 2 before calling `prfw.gather.scalar.offset.*`.
- Risks/study notes: this file, together with `prfb/prfh/prfd`, is a compact study set for understanding how Clang encodes SVE memory element size into IR type, predicate width, and scaled offset math.
