# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Utils.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Utils.cpp`
- Purpose: collects shared GlobalISel helpers for register constraints, diagnostics, constant/value analysis, vector splitting/merging, dead-instruction cleanup, debug salvage, poison/undef reasoning, and low-level type algebra.
- Important symbols: `constrainOperandRegClass`, `constrainSelectedInstRegOperands`, `reportGISelFailure`, `getIConstantVRegValWithLookThrough`, `getFConstantVRegValWithLookThrough`, `extractParts`, `extractVectorParts`, `ConstantFold*` helpers, `isKnownToBeAPowerOfTwo`, `getLCMType`/`getCoverTy`/`getGCDType`, `eraseInstrs`, `salvageDebugInfo`, `canCreateUndefOrPoison`, `isGuaranteedNotToBe*`, `GIConstant::getConstant`, `GFConstant::getConstant`.
- Dependencies: very broad: GISel observers, `MachineIRBuilder`, `MIPatternMatch`, `RegisterBankInfo`, `TargetLowering`, `TargetInstrInfo`, LLVM constant/APInt/APFloat utilities, size-optimization helpers.
- Integration role: this is the shared toolbox used across most GlobalISel passes; many seemingly unrelated transforms depend on these helpers for legality-safe constant folding and MIR structural queries.
- Risks: many analyses assume SSA and only look through a small opcode set; undef/poison reasoning is conservative and recursion-bounded; vector/type helpers explicitly reject fixed/scalable mixes in some cases; dead-instruction erasure and lost-debug-location tracking require callers to use observer/checkpoint patterns correctly.
- Study notes: the constant-lookthrough template near the middle is a hotspot utility used everywhere; for behavior questions, separate “query helpers” from “mutating helpers” because this file mixes both policy-free utilities and transformation-sensitive routines.
