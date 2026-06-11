# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SLSHardening.cpp

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SLSHardening.cpp`

- **Purpose:** AArch64 machine pass for straight-line speculation hardening. It inserts speculation barriers after returns/indirect branches and rewrites `BLR*`-style indirect calls through generated thunks.
- **Important symbols:** `ThunkKind`, `ThunksSet`, `SLSHardeningInserter`, `insertSpeculationBarrier`, `convertBLRToBL`, `populateThunk`, `hardenReturnsAndBRs`, and `hardenBLRs`. Thunk names use the fixed `__llvm_slsblr_thunk_` prefix.
- **Dependencies/configuration:** Depends on `AArch64Subtarget` hardening flags (`hardenSlsBlr`, `hardenSlsRetBr`, `hardenSlsNoComdat`) and on generic thunk infrastructure from `IndirectThunks.h`. Pointer-auth thunks request `+pauth` target attrs.
- **Integration role:** Works at MIR/module level: it can create new thunk functions in `MachineModuleInfo`, normalize their bodies, emit `MOV x16, xN` as `ORRXrs`, then branch via `BR`/`BRAA`/`BRAB`/`BRAAZ`/`BRABZ` and end with a barrier. Original `BLR*` instructions become `BL thunk_symbol`.
- **Risks/quirks:** Correctness relies on prior codegen not producing hardenable `BLR*` using `x16`, `x17`, or `lr`; the file documents that assumption but does not enforce it at rewrite time. Internal register-index mapping assumes AArch64 GPR numbering stability, especially around `FP` and `XZR`.
- **Study notes:** The key split is “barrier after control-flow terminator” vs “indirect call thunking.” `populateThunk()` is the best place to understand the exact emitted mitigation sequence and why SB is deliberately avoided inside thunks.
