# Research: sources/llvm-project/llvm/lib/CodeGen/CFIInstrInserter.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CFIInstrInserter.cpp`
- Purpose: computes CFA/CSR-save state at basic-block boundaries, verifies predecessor/successor consistency, and inserts compensating CFI instructions at block starts when layout breaks linear unwind assumptions.
- Important symbols/configuration: hidden flag `verify-cfiinstrs`; per-block `MBBCFAInfo` records incoming/outgoing CFA register/offset and CSR-saved bitsets; `CSRSavedLocation` tracks where a callee-saved register lives (`Register` or `CFAOffset`).
- Dependencies/integration: consumes existing `CFI_INSTRUCTION`s from `MachineFunction::getFrameInstructions()`, uses `TargetFrameLowering` for initial CFA and full-section callee-saved frame moves, and inserts new `TargetOpcode::CFI_INSTRUCTION` MIs with `BuildMI`.
- Risks/study notes: `calculateOutgoingCFAInfo` explicitly does not fully support `cfi_llvm_def_aspace_cfa` or general `remember_state`/`restore_state`; propagation is a simple forward successor walk from entry, so assumptions about entry-based CFA state are important.
