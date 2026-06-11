# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-faminmax.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-faminmax.c`
- Purpose: verifies that `vamin*`/`vamax*` NEON intrinsics are rejected when `+neon` is enabled but `+faminmax` is not.
- Important symbols/config: global test vectors of `float16x*`, `float32x*`, `float64x2_t`; `test()` calls `vamin_f16`, `vaminq_f32`, `vamaxq_f64`, etc. `RUN:` uses `-emit-llvm -verify`.
- Dependencies/integration: depends on `<arm_neon.h>` inline wrappers carrying `target("faminmax")` requirements; this checks Clang’s feature gating on always-inline intrinsic definitions.
- Risks/study notes: diagnostics come from inline wrapper feature requirements, not parser-only checks; useful for separating extension availability from plain NEON availability.
