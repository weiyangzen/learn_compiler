# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_exth.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_exth.c`
- Purpose: analogous to `extb`, but for halfword extension builtins `svexth_*` using sign-extend (`sxth`) or zero-extend (`uxth`) into 32- and 64-bit lanes.
- Important symbols/config: same ACLE macro structure and SME streaming attribute handling; covers `_z/_m/_x` but only widening targets valid for halfword extension.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.sxth.*` and `llvm.aarch64.sve.uxth.*`; predicate-width adaptation via `convert.from.svbool.*`.
- Integration role: ensures Clang emits the correct extend intrinsic and passes the right inactive seed value for each predication mode.
- Risks: easy place for signed/unsigned confusion or incorrect predicate narrowing; less breadth than `extb`, so regressions in unsupported widths would need separate tests elsewhere.
- Study notes: together with `acle_sve_extb.c`, this shows a consistent lowering template for masked lane-extension operations, differing only in the extend opcode and supported destination widths.
