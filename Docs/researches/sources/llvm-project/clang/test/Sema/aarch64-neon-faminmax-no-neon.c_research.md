# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-neon.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-neon.c`
- Purpose: complement to the previous test; verifies the same `vamin*`/`vamax*` APIs fail when `+faminmax` is present but `+neon` is absent.
- Important symbols/config: same intrinsic family and vector globals; `RUN:` flips the feature setup to `-target-feature +faminmax` only.
- Dependencies/integration: still relies on `<arm_neon.h>` wrappers, but here the expected failure is the baseline `neon` requirement rather than the secondary `faminmax` requirement.
- Risks/study notes: shows feature dependencies are conjunctive; a subfeature does not imply the base SIMD feature in Clang’s semantic model.
