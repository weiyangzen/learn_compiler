# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBanks.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBanks.td`
- Purpose: defines the ARM register banks used to generate register-bank metadata.
- Important symbols: `GPRRegBank` for `[GPR, GPRwithAPSR]` and `FPRRegBank` for `[HPR, SPR, DPR, QPR]`.
- Dependencies: register classes from `ARMRegisterInfo.td` and TableGen `RegisterBank` support.
- Integration role: feeds `ARMGenRegisterBank.inc`, which `ARMRegisterBankInfo` uses at runtime.
- Risks and study notes: bank partitioning is intentionally coarse; all scalar/vector FP classes collapse into one FPR bank, and status/control registers are not modeled as separate banks here.
