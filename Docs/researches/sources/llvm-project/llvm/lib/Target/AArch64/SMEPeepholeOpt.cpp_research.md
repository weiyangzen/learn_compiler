# Research: sources/llvm-project/llvm/lib/Target/AArch64/SMEPeepholeOpt.cpp

Source group: `group-006428-329e37e05358`
Grouped report: `Docs/researches/groups/group-006428-329e37e05358_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/SMEPeepholeOpt.cpp`
Purpose: Defines an AArch64 `MachineFunctionPass` that performs two SME-specific late MIR peephole optimizations: removing canceling `smstart`/`smstop` pairs, and rewriting certain `REG_SEQUENCE` patterns into `FORM_TRANSPOSED_REG_TUPLE_*_PSEUDO` pseudos to improve register allocation for multi-vector code.

Important symbols/configuration:
- `SMEPeepholeOpt : MachineFunctionPass`: main pass, preserves CFG and requires MIR in SSA form.
- `runOnMachineFunction`: gates on `skipFunction`, `hasSME()`, and only applies `REG_SEQUENCE` folding when the subtarget is already `isStreaming()`.
- `optimizeStartStopPairs`: scans each `MachineBasicBlock` for matching `AArch64::MSRpstatesvcrImm1` / `AArch64::MSRpstatePseudo` pairs and deletes them when intervening instructions are proven safe.
- `visitRegSequence`: recognizes 2-lane or 4-lane tuple assembly patterns where each input is a `COPY` from a `ZPR{2,4}StridedOrContiguousRegClass` source and replaces the `REG_SEQUENCE`.
- `isMatchingStartStopPair`: requires same SVCR field, opposite start/stop polarity, same conditionality, and for conditional pseudos also identical predicate/immediate/regmask state plus the same non-physical saved-state register.
- `ChangesStreamingMode`: only counts `SVCRSM` and `SVCRSMZA` writes as streaming-mode changes.
- `isSVERegOp`: conservative helper that detects physical or virtual Z/P register operands and blocks pair removal across relevant `COPY` barriers.

Dependencies:
- Uses AArch64 backend internals: `AArch64InstrInfo`, `AArch64Subtarget`, `AArch64MachineFunctionInfo`, register classes like `ZPR2StridedOrContiguousRegClass`, and SVCR enums such as `AArch64SVCR::SVCRSM`.
- Relies on LLVM MIR infrastructure: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, `TargetRegisterInfo`, `BuildMI`, and pass registration via `INITIALIZE_PASS`.

Integration role:
- Runs as an MIR-level cleanup/normalization pass in the AArch64 backend for SME-enabled targets.
- Besides deleting redundant mode transitions, it updates `AArch64FunctionInfo::setHasStreamingModeChanges(false)` when all counted SM changes were removed, which can affect later backend decisions about function SME state handling.
- The tuple-form rewrite is explicitly scoped to streaming mode functions, tying it to SME/SVE codegen quality rather than generic MIR canonicalization.

Risks:
- The start/stop removal logic is intentionally conservative and block-local only; it will miss cross-block or more complex safe cases.
- `FunctionHasAllSMChangesRemoved` is accumulated with `|=`, so clearing `hasStreamingModeChanges` depends on any block reporting that all of its counted SM changes were removed, not on proving that the whole function is free of remaining changes; this is worth checking against intended semantics.
- Safety around intervening instructions is whitelist-based; backend changes introducing new harmless opcodes require explicit updates here or optimization coverage regresses.
- `visitRegSequence` assumes single-def SSA patterns (`getOneDef`) and exact register classes, so it is brittle to upstream changes in copy formation or class selection.

Study notes:
- Read this together with the definitions of `MSRpstatesvcrImm1`, `MSRpstatePseudo`, and the `FORM_TRANSPOSED_REG_TUPLE_*_PSEUDO` pseudos to understand operand layouts and why operand indices are hardcoded.
- The optimization logic is centered on preserving streaming-mode semantics, not general instruction equivalence; the ZA-related pseudo whitelist shows the distinction between ZA state and streaming mode.
- The `REG_SEQUENCE` rewrite is a targeted pattern-match for tuple construction from copied subvectors; the comments include the canonical motivating example and are the best guide to intended legality.
