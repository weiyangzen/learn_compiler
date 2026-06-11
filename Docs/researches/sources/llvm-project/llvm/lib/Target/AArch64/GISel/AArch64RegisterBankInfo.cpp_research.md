# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.cpp

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.cpp`
- Purpose: target-specific GlobalISel register-bank chooser for AArch64. It decides whether generic virtual registers/instructions should live in GPR, FPR, or CCR banks, and rewrites some MIR when the chosen bank requires type widening/truncation.
- Initialization: `AArch64RegisterBankInfo::AArch64RegisterBankInfo` runs once via `llvm::call_once`, validates TableGen-generated bank data (`AArch64GenRegisterBank.inc` / `.def`), asserts bank coverage/maximum sizes, and checks static `PartialMapping`/`ValueMapping` layout consistency.
- Important symbols: `copyCost` models cross-bank copy cost asymmetrically for `GPR<->FPR` (`FMOV`-style moves). `getInstrAlternativeMappings` exposes multiple legal bankings for `G_OR`, `G_BITCAST`, and 64-bit `G_LOAD`. `getInstrMapping` is the main heuristic engine. `applyMappingImpl` performs custom MIR rewrites for small scalar constants/loads/stores and vector element insertion/dup cases.
- FP/GPR heuristics: `preferGPRForFPImm` prefers integer materialization of some `G_FCONSTANT`s when they are store-only, not representable as `fmov`, but still legal without forcing constant-pool loads. `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, `prefersFPUse`, and `isPHIWithFPConstraints` recursively classify generic ops and a curated intrinsic list to bias mapping toward FPRs.
- Rewriting behavior: small scalar `G_CONSTANT`/`G_LOAD`/`G_STORE` on GPR are widened to 32 bits and truncated back as needed; `foldTruncOfI32Constant` removes `trunc(constant i32)` patterns to help selection; `G_INSERT_VECTOR_ELT` and `AArch64::G_DUP` widen small GPR scalar operands to 32 bits before default mapping.
- Dependencies: heavily coupled to LLVM GISel MIR APIs (`MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `GIntrinsic`) and AArch64 target helpers (`AArch64Subtarget`, `AArch64TargetLowering`, `AArch64_AM::isAdvSIMDModImmType4`).
- Integration role: this file sits between legalization and instruction selection. Its output determines bank copies, legal operand shapes, and whether later selector patterns see FPR-native or GPR-native values.
- Risks/study notes: the logic is heuristic-rich and opcode-specific. Custom mapping IDs must stay synchronized with `getInstrAlternativeMappings`/`applyMappingImpl`. Recursive FP-constraint search is depth-limited (`MaxFPRSearchDepth = 2`), so edge cases can depend on MIR shape. Many comments note costs should eventually come from the scheduling model rather than hardcoded constants.
