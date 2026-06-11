# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.h

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.h`
- Purpose: declaration wrapper around generated ARM register-bank metadata plus the target-specific override point.
- Important symbols: `ARMGenRegisterBankInfo` from `GET_TARGET_REGBANK_CLASS`, and final `ARMRegisterBankInfo` with constructor plus `getInstrMapping` override.
- Dependencies: `llvm/CodeGen/RegisterBankInfo.h` and generated `ARMGenRegisterBank.inc`.
- Integration role: public target-facing interface consumed by ARM GlobalISel code.
- Risks and study notes: almost all structure comes from generated code; the only visible target customization point is instruction mapping.
