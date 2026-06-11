# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qsubr.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qsubr.c`
- Purpose: companion codegen test for reversed saturating subtract builtins `svqsubr*`, again covering signed/unsigned, `_z/_m/_x`, and scalar `_n_` forms.
- Important symbols/config: same `SVE_ACLE_FUNC` overloading shim and `RUN:` matrix as `qsub.c`; requires `+sve +sve2` and checks both C and C++ manglings.
- Dependencies and lowering: direct forms use `llvm.aarch64.sve.sqsubr*` / `uqsubr*`; several `_x` forms lower to non-`r` `.u` intrinsics with operands swapped, which the checks make explicit; scalar forms are splatted before the intrinsic call.
- Integration role: validates that Clang preserves reversed-operand semantics from ACLE spelling down to LLVM IR, especially where the backend canonicalizes onto existing `.u` intrinsics.
- Risks: operand order is the main hazard here; regressions can silently produce ordinary subtract instead of reverse subtract if only intrinsic family is checked superficially.
- Study notes: compare this file directly with `qsub.c`; the key difference is operand ordering in the checked calls, especially in `_x` and `_n_*_x` cases.
