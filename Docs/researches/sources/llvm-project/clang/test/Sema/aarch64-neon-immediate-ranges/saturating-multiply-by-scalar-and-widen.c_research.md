# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-by-scalar-and-widen.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-by-scalar-and-widen.c`
- Purpose: immediate-range validation for saturating multiply-by-element, widening, and rounded high-half families.
- Important symbols/config: tests `vqdmull*`, `vqdmulh*`, `vqrdmulh*` and scalar helpers (`vqdmullh`, `vqdmulhh`, `vqrdmulhh`, `vqdmulls`, `vqdmulhs`, `vqrdmulhs`) for `s16` and `s32`.
- Dependencies/integration: depends on `<arm_neon.h>`; integrates with a large set of related scalar/vector overloads sharing lane metadata.
- Risks/study notes: broad mechanical coverage, but valuable because the same lane-rule must propagate consistently across widening, non-widening, high-half, and rounded variants.
