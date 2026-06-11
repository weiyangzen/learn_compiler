# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp`
- Purpose: main GlobalISel IR-to-MIR lowering pass. It walks LLVM IR, creates generic virtual registers, builds generic MIR, lowers control flow/calls/intrinsics/memory/debug records, and prepares later legalization/selection.
- Important symbols/config:
  - `IRTranslator` is a `MachineFunctionPass`; pass deps include `TargetPassConfig`, `GISelCSEAnalysisWrapperPass`, `StackProtector`, TLI/libcall wrappers, and opt-only AA/BPI/AssumptionCache.
  - `EnableCSEInIRTranslator` gates use of `CSEMIRBuilder`.
  - `reportTranslationError` marks `FailedISel` and either emits ORE remarks or aborts based on `GlobalISelAbort`.
  - Core state: `VMap` for `Value -> vregs/offsets`, `FrameIndices`, `MachinePreds`, `SwiftError`, `SL` (`GISelSwitchLowering`), `EntryBuilder`/`CurBuilder`.
- Dependencies/integration:
  - Heavy target hooks via `CallLowering`, `TargetLowering`, `InlineAsmLowering`, `TargetInstrInfo`, `TargetFrameLowering`, `TargetRegisterInfo`.
  - Produces generic opcodes consumed by `Legalizer` and `InstructionSelect`.
  - Preserves/uses profile and alias data for branch probabilities, invariant loads, switch lowering, memory flags, and remarks.
- Notable implementation areas:
  - Register/materialization helpers: `getOrCreateVRegs`, `allocateVRegs`, `translate(const Constant&, Register)`, `getOrCreateFrameIndex`.
  - CFG lowering: unconditional/conditional branches, merged boolean-branch lowering, `switch` via ranges/jump tables/bit tests, `invoke`/EH destinations, `callbr`.
  - Memory/aggregate lowering: split aggregate loads/stores by offsets, `extractvalue`/`insertvalue`, GEP lowering with flag propagation.
  - Intrinsics: large dispatch in `translateKnownIntrinsic`, including mem intrinsics, overflow/fixed-point ops, constrained FP, convergence control, stack protector/guard, vector reductions, traps, FP env/mode, vector extract/insert.
  - Debug support: `translateDbgValueRecord`, `translateDbgDeclareRecord`, attached `DbgRecord` lowering, plus `DILocationVerifier` in debug builds.
  - Finalization: pending PHI population, entry block splicing, stack protector epilogue injection, Swift error propagation.
- Risks:
  - Many explicit unsupported paths return `false` and trigger fallback/failure: big-endian unless target opts in, Windows dynamic alloca/CFG/call cases, some EH/statepoint/callbr/inline-asm cases, BF16 when extended LLT disabled.
  - Correctness depends on subtle bookkeeping: `MachinePreds` for PHIs, branch probabilities, debug locations, split aggregate offsets, tail-call short-circuiting.
  - Large monolithic dispatch makes regressions easy when adding intrinsics/opcodes.
- Study notes:
  - Read `runOnMachineFunction` first to understand lifecycle, then `translate(const Instruction&)`, then the helper clusters: calls/intrinsics, branches/switches, memory, debug info.
  - The most integration-heavy seams are `CallLowering`, `GISelSwitchLowering`, and target-lowering memory/stack-protector hooks.
