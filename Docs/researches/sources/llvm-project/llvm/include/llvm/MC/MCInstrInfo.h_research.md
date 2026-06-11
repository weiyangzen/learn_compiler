# Research: sources/llvm-project/llvm/include/llvm/MC/MCInstrInfo.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrInfo.h`
- Purpose and key symbols: top-level instruction-set descriptor holding the opcode table, instruction name pool, deprecation metadata, and optional hwmode-dependent register-class tables. `InitMCInstrInfo` wires raw table pointers; `get` returns `MCInstrDesc`, `getName` resolves opcode names, `getDeprecatedInfo` is ABI-visible.
- Integration, risks, study notes: consumers treat this as the stable lookup service for opcode metadata. Notable implementation detail: descriptors are indexed “backwards” from `LastDesc`, so the table layout contract with generated code is non-obvious and worth remembering when tracing memory or debugging corrupted metadata.
