# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmla.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmla.c`
- Purpose: Regression test for `svnmla*` negative multiply-accumulate intrinsics.
- Important symbols/config: Same structure as `nmad`: `f16/f32/f64`, `_z/_m/_x`, plus `_n_` scalar variants; checks `llvm.aarch64.sve.fnmla.*` and `fnmla.u.*`.
- Dependencies: `<arm_sve.h>`, predicate conversion intrinsics, scalar broadcast IR for `_n_`, and FileCheck.
- Integration role: Confirms the direct lowering path for `svnmla` and the correct inactive-lane handling for each predication mode.
- Risks: Because `svnmla` and related fused ops differ only by sign/accumulate convention, a subtle operand/sign bug could pass casual review; this file only validates the exact expected IR for the covered overloads.
- Study notes: Compare with `acle_sve_nmad.c`: `svnmla` generally lowers directly to `fnmla`, whereas `svnmad` sometimes lowers through a reordered equivalent.
