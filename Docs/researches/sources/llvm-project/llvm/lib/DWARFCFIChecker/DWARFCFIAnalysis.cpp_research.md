# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIAnalysis.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIAnalysis.cpp`
- Purpose: validates whether emitted CFI updates are consistent with machine-instruction register writes by comparing previous and current DWARF unwind rows per instruction.
- Important symbols/config: `CFARegOffsetInfo`, `getCFARegOffsetInfo`, `getUnwindRuleRegSet`, `DWARFCFIAnalysis::update`, `checkRegDiff`, and `checkCFADiff`; constructor seeds initial unwind state, marks tracked regs as `same_value`, and applies prologue directives.
- Dependencies/integration: uses `DWARFCFIState`, DWARF low-level unwind rows, `MCInstrInfo`, `MCRegisterInfo`, helper register utilities from `Registers.h`, and `MCContext` diagnostics for warnings/errors.
- Risks/study notes: many validation cases intentionally degrade to warnings because expression support and full structural/rule-delta checking are incomplete. Initial assumptions are explicitly marked TODOs, so diagnostics may be conservative or imprecise around initial frame state semantics.
