# Research: sources/llvm-project/llvm/include/llvm/Target/TargetCallingConv.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetCallingConv.td`
- Purpose: declarative DSL for target calling convention lowering.
- Important symbols/configuration: `CCAction` hierarchy models matching and assignment steps: predicates (`CCIfType`, `CCIf`, `CCIfVarArg`, `CCIfByVal`, `CCIfCC`, etc.), location assignment (`CCAssignToReg`, `CCAssignToStack`, shadow/register-tuple variants), type transforms (`CCPromoteToType`, `CCBitConvertToType`, `CCTruncToType`, `CCPassIndirect`), delegation (`CCDelegateTo`), and convention containers (`CallingConv`, `CustomCallingConv`, `CalleeSavedRegs`).
- Dependencies: depends on `ValueType`, `Register`, and calling-convention lowering runtime concepts like `ArgFlags` and `State`, referenced in predicate strings.
- Integration role: targets instantiate these actions to generate argument/return lowering tables and preserved-register masks consumed by calling-convention lowering and prologue/epilogue code.
- Risks: predicate strings are embedded C++ snippets (`ArgFlags...`, `State...`), so schema-level type safety is limited. Ordering of actions is semantically important because the first matching assignment action can consume an argument.
- Study notes: the file is small but semantically dense. To understand a target CC, track the ordered `Actions` list in its `CallingConv` defs and how they fall through from predicates to assignments.
