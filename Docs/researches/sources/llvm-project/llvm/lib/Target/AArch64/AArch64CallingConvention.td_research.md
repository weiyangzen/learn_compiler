# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.td

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.td`
- **Purpose:** primary declarative source for AArch64 calling-convention rules and callee-saved-register sets, later compiled into generated C++ logic.
- **Key symbols/config:** helper predicates `CCIfBigEndian`, `CCIfILP32`, `CCIfSubtarget`; shared rule block `AArch64_Common`; calling-convention defs including `CC_AArch64_AAPCS`, `RetCC_AArch64_AAPCS`, `CC_AArch64_Win64PCS`, `CC_AArch64_Arm64EC_VarArg`, `CC_AArch64_Arm64EC_Thunk`, `CC_AArch64_Arm64EC_Thunk_Native`, Darwin PCS variants, `CC_AArch64_GHC`, and `CC_AArch64_Preserve_None`.
- **Arm64EC specifics visible here:** dedicated vararg ABI, thunk ABI matching x64 register/stack layout with Arm64 register names, `CFGuardTarget` register assignments, Arm64EC return-register mapping, and custom callee-save set `CSR_Win_AArch64_Arm64EC_Thunk`.
- **Dependencies/integration:** references custom C++ callbacks `CC_AArch64_Custom_Block` and `CC_AArch64_Custom_Stack_Block`, plus `AArch64Subtarget` predicates. The many `CSR_*` definitions feed regmask/callee-save generation across normal, Darwin, Windows, SVE/SME, TLS, runtime, and shadow-call-stack variants.
- **Risks:** rule order is semantic; earlier matches shadow later ones. Split-`i128`, byval, `sret`/`inreg`, vector-shadow-register rules, and Preserve-None register ordering are subtle and easy to break. CSR ordering also matters for frame layout, as comments note.
- **Study notes:** start with `AArch64_Common`, then compare the Win64, Arm64EC, and Darwin deltas. The CSR section is as important as the CC section because frame lowering depends on it.
