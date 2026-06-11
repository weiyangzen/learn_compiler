# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/aarch64-sme2-attrs.cpp

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/aarch64-sme2-attrs.cpp`
- Purpose: checks LLVM IR function attributes generated from SME2 `zt0` and combined `za`/`zt0` arm state attributes.
- Important symbols/configuration: functions are declared `extern "C"` and use `__arm_in`, `__arm_out`, `__arm_inout`, `__arm_preserves`, and `__arm_new` over `"zt0"` alone or `("za", "zt0")` together. Pipeline runs `mem2reg` and `inline` before `FileCheck`.
- Dependencies: Clang frontend attribute lowering; expected LLVM attributes include `"aarch64_in_zt0"`, `"aarch64_out_zt0"`, `"aarch64_inout_zt0"`, `"aarch64_preserves_zt0"`, and `"aarch64_new_zt0"`.
- Integration role: confirms source-level SME2 state-sharing annotations survive to IR as backend-visible attributes, which matters for ABI/state management.
- Risks: this file only checks the pure `zt0` attribute strings explicitly; combined ZA+ZT0 function labels are checked, but their final attribute spellings are not exhaustively listed here.
- Study notes: this is the clearest small reference in the set for how arm state attributes become LLVM function attributes.
