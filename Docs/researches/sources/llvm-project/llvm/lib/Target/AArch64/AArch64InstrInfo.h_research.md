# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.h

Source group: `group-006404-6989d53df7aa`
Grouped report: `Docs/researches/groups/group-006404-6989d53df7aa_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.h`

Defines the AArch64 target’s `TargetInstrInfo` surface for LLVM codegen. This header is the central contract between generic machine-level passes and AArch64-specific instruction semantics: instruction sizing, copies, stack-slot loads/stores, branch analysis/insertion, compare optimization, machine combiner patterns, outlining, frame-index rewriting, SVE/SME metadata handling, pointer-auth op selection, and target-specific verification.

Important symbols and configuration:
- `AArch64InstrInfo final : public AArch64GenInstrInfo` is the main class. It owns `AArch64RegisterInfo RI` and a `const AArch64Subtarget &Subtarget`, so most behavior is parameterized by subtarget features.
- `MOSuppressPair` and `MOStridedAccess` are `MachineMemOperand` target flags; `FALKOR_STRIDED_ACCESS_MD` names related metadata. These feed load/store pairing and microarchitecture-specific heuristics.
- `AArch64MachineCombinerPattern` is a large target-private enum describing rewrite patterns for dependency-length reduction and fused multiply-add/sub forms across scalar FP, integer, NEON, and indexed vector forms. This is the target-specific vocabulary used by the machine combiner.
- Static query helpers like `isGPRZero`, `isGPRCopy`, `isLdStPairSuppressed`, `hasUnscaledLdStOffset`, `getMemScale`, `isPreLd/St`, `isZExtLoad`, `isSExtLoad`, `isPairedLdSt`, `isFpOrNEON`, `isHForm`, `isQForm`, `hasBTISemantics`, and opcode classifiers (`isUncondBranchOpcode`, `isCondBranchOpcode`, `isIndirectBranchOpcode`, `isIndirectCallOpcode`, `isPTrueOpcode`) expose canonical instruction properties to later passes.
- Memory/addressing APIs are prominent: `getAddrModeFromMemoryOp`, `canFoldIntoAddrMode`, `emitLdStWithAddr`, `getMemOperandsWithOffsetWidth`, `getMemOperandWithOffsetWidth`, `getMemOpInfo`, `isLegalAddressingMode`, and frame helpers like `rewriteAArch64FrameIndex`, `isAArch64FrameOffsetLegal`, `emitFrameOffset`.
- Control-flow hooks include `analyzeBranch`, `insertBranch`, `removeBranch`, `getBranchDestBlock`, `reverseBranchCondition`, `canInsertSelect`, `insertSelect`, `optimizeCondBranch`, and loop pipelining analysis.
- Outlining support is extensive: `isFunctionSafeToOutlineFrom`, `getOutliningCandidateInfo`, `getOutliningTypeImpl`, `getOutlinableRanges`, `buildOutlinedFrame`, `insertOutlinedCall`, plus private fixup logic.
- Security/ABI-relevant helpers include `createPauthEpilogueInstr`, `getBLRCallOpcode`, `getXPACOpcodeForKey`, `getAUTOpcodeForKey`, `getPACOpcodeForKey`, and `getBranchOpcodeForKey`, which encode pointer-auth instruction selection rules.
- TSFlag bitfield macros and `namespace AArch64` enums (`ElementSizeType`, `DestructiveInstType`, `FalseLaneType`, `SMEMatrixType`, `InstrFlagIsWhile`, `InstrFlagIsPTestLike`) define how generated instruction records encode semantic categories for SVE/SME and destructive operand behavior.

Dependencies:
- Includes target-local `AArch64.h` and `AArch64RegisterInfo.h`, generic LLVM codegen interfaces (`TargetInstrInfo.h`), `TypeSize`, and generated `AArch64GenInstrInfo.inc`.
- Depends heavily on LLVM machine IR types: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineOperand`, `MachineMemOperand`, `StackOffset`, `LocationSize`, `TypeSize`, `LiveIntervals`, `VirtRegMap`, `MachineModuleInfo`, and outliner/pipeliner support classes.
- Generated tables from `AArch64GenInstrInfo.inc` are part of the public contract here via `GET_INSTRINFO_HEADER` and `GET_INSTRINFO_HELPER_DECLS`.

Integration role:
- This header is the declaration hub for the AArch64 backend’s instruction semantics, consumed by register allocation, frame lowering, PEI, branch folding, outlining, if-conversion/select insertion, post-RA expansion, machine combiner, verifier, and serialization paths.
- It bridges generic LLVM passes to AArch64-specific details without exposing implementation here; many generic optimizations will probe target legality exclusively through these methods.
- The inline opcode/key mapping helpers are ABI- and security-sensitive because they choose exact authenticated branch/call/strip/sign/auth instructions.

Risks:
- This is a dense semantic choke point; incorrect classification helpers can silently miscompile multiple passes at once, especially memory-folding, branch analysis, compare optimization, and frame-index rewriting.
- The many scalar/vector/SVE/SME/pointer-auth cases imply high feature-interaction risk. Subtarget-sensitive behavior must stay aligned with opcode tables and generated TSFlags.
- Comments note heuristic-only APIs (`isStoreToStackSlotPostFE`, `isLoadFromStackSlotPostFE`), so downstream callers must not rely on them for correctness.
- Frame-offset helpers and scalable-vector offset decomposition (`decomposeStackOffsetForFrameOffsets`, `decomposeStackOffsetForDwarfOffsets`) are ABI/debug-info sensitive; bugs here can break unwinding or CFI.
- Inline PAC/AUT/XPAC/branch opcode selectors assert on unsupported keys or misuse; callers must maintain the intended IA/IB vs DA/DB constraints.

Study notes:
- Read this as an index of backend responsibilities rather than implementation detail; the most important clusters are memory addressing, branch/control-flow manipulation, combiner patterns, frame/CFI support, and outlining.
- The static opcode/property helpers are good anchors for tracing behavior in corresponding `.cpp` implementations.
- The TSFlag enums near the end are important for understanding how generated instruction descriptions communicate semantic metadata into hand-written target logic.
- `UsedNZCV`, `examineCFlagsUse`, and `isNZCVTouchedInInstructionRange` indicate a separate concern around condition-flag liveness and compare folding; that is a likely hotspot for branch and compare optimizations.
