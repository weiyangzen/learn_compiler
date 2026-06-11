# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/bfloat16.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/bfloat16.c`
- Purpose: exhaustive immediate-range validation for BF16 NEON intrinsics, using valid low/high boundary values and invalid `-1` / one-past-end values.
- Important symbols/config: covers lane duplication/extraction/set/copy, lane loads/stores, BF16 dot-product (`vbfdot*`) and BF16 multiply-accumulate (`vbfmlal*`, `vbfmlalt*`). `RUN:` requires `+neon +bf16`.
- Dependencies/integration: depends on `<arm_neon.h>` and `<arm_bf16.h>` type/intrinsic definitions; integrates with Clang’s constant-immediate argument validation logic for BF16 forms.
- Risks/study notes: broad but mechanical coverage; the useful pattern is mapping each intrinsic family to the exact lane cardinality implied by source vector width.
