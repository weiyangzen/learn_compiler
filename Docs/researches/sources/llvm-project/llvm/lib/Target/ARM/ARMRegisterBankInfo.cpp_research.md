# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.cpp

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.cpp`
- Purpose: manual GlobalISel register-bank mapping for ARM.
- Important symbols: `PartialMappingIdx`/`PartMappings` define 32-bit GPR, 32-bit SPR, and 64-bit DPR bank slices; `ValueMappings` encodes common 3-operand bank layouts; `ARMRegisterBankInfo::getInstrMapping` hardcodes mappings for many generic opcodes.
- Dependencies: generated `ARMGenRegisterBank.inc`, register-class IDs from generated ARM register info, `MachineRegisterInfo` type queries, `TargetOpcode`, and `ARMSubtarget` for VFP availability checks.
- Integration role: decides which register bank generic MIR values should live in before instruction selection; constructor also validates that the generated GPR bank covers the expected ARM register classes.
- Risks: heavily hand-written and size-specific; many opcodes assume only 32-bit or 64-bit types, some patterns are deliberately narrow (`G_SELECT`, `G_ICMP`, `G_MERGE_VALUES`, `G_UNMERGE_VALUES`), and unsupported cases return invalid mappings; integer ops are explicitly “abusing” GPR-only mapping for now.
- Study notes: non-generic instructions first try generated/default logic, but generic ops and `G_PHI` take the custom path; debug-only checks assert no FPR bank is used on subtargets without VFP2.
