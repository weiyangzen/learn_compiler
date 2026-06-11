# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_revd.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_revd.c`
- Purpose: broad codegen test for `svrevd*`, covering integer, floating-point, `bfloat16`, and `mfloat8` element types across `_z/_m/_x` predication forms, plus SME/SVE streaming-mode compatibility.
- Important symbols/config: `MODE_ATTR` resolves to `__arm_streaming` or `__arm_streaming_compatible` under SME feature macros; `RUN:` lines exercise SVE2.1, SME-only, SVE+SME, C/C++, and assembly-only compilation.
- Dependencies and lowering: all forms call `llvm.aarch64.sve.revd.*` with type-specific overloads; narrower lanes require `svbool` conversion; inactive semantics are expressed by first operand `zeroinitializer`, `inactive`, or `undef`.
- Integration role: this is both a builtin mapping test and a mode/feature test, showing `revd` availability across classic SVE and SME streaming-capable contexts.
- Risks: widest surface area in this group; fragile against type-system changes, feature gating, or new FP8/BF16 lowering details; the mixed `+sme`/`+sve2p1` run matrix is easy to accidentally narrow.
- Study notes: useful reference for how one ACLE builtin family scales across many element types; also a good example of how newer scalar/vector types reuse one intrinsic family with different LLVM IR element types.
