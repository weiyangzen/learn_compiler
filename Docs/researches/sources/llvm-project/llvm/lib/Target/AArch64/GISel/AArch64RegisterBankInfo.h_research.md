# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.h

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64RegisterBankInfo.h`
- Purpose: declaration surface for the AArch64 GISel register-bank implementation.
- Important structure: `AArch64GenRegisterBankInfo` extends `RegisterBankInfo` with AArch64-specific static mapping tables and helpers. It defines `PartialMappingIdx` for GPR/FPR sizes and `ValueMappingIdx` for precomputed same-bank, cross-bank-copy, `G_FPEXT`, and special shift mappings.
- Key APIs: `getValueMapping`, `getCopyMapping`, `getFPExtMapping`, and `getRegBankBaseIdxOffset` are the low-level mapping helpers consumed by the `.cpp` logic. `AArch64RegisterBankInfo` overrides `applyMappingImpl`, `copyCost`, `getRegBankFromRegClass`, `getInstrAlternativeMappings`, and `getInstrMapping`.
- FP classification helpers: private methods `isPHIWithFPConstraints`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, `prefersFPUse`, and `isLoadFromFPType` encapsulate the bank-selection heuristics.
- Dependencies: depends on LLVM GISel `GenericMachineInstrs.h`, `RegisterBankInfo.h`, and generated `AArch64GenRegisterBank.inc`.
- Integration role: this header defines the contract consumed by other AArch64 GISel components; the generated bank declarations plus hand-written heuristics are intentionally layered here.
- Risks/study notes: the file documents that this should eventually be more fully TableGen-generated. The enum index values are ABI-like within this implementation because the `.cpp` asserts exact ordering and offsets.
