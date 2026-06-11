# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_movlb.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_movlb.c`
- Purpose: Covers widening move-low intrinsics `svmovlb_*` for signed and unsigned integers.
- Important symbols/configuration: Uses only basic `+sve +sve2` runs; overloaded/non-overloaded ACLE names are both exercised.
- Dependencies/integration: Calls lower to `llvm.aarch64.sve.{sshllb,ushllb}` with shift immediate `0`, showing these ACLE builtins are implemented as widen-left-shift-by-zero operations.
- Risks/study notes: This file is useful for understanding that “movlb” is a semantic wrapper over `sshllb/ushllb`, not a distinct LLVM intrinsic family.
