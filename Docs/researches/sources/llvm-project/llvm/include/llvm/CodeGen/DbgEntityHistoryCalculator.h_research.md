# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DbgEntityHistoryCalculator.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DbgEntityHistoryCalculator.h`
- Purpose: declares utilities to reconstruct machine-level debug entity lifetimes: variable value ranges (`DbgValueHistoryMap`), label mappings (`DbgLabelInstrMap`), and instruction order (`InstructionOrdering`).
- Important symbols: `InstructionOrdering::initialize/isBefore` assigns per-`MachineInstr` ordinals and explicitly warns state is invalid after `MachineFunction` mutation; `DbgValueHistoryMap::Entry` models either `DbgValue` or `Clobber` with `EndIndex` links; `calculateDbgEntityHistory` is the top-level population routine.
- Dependencies/integration: depends on `MachineInstr`, `MachineFunction`, `TargetRegisterInfo`, `LexicalScopes`, `DINode`, `DILocation`; `trimLocationRanges` ties variable histories back to lexical scope and instruction ordering.
- Risks/study notes: pointer-keyed maps and index-linked entries imply lifetime/invalidation sensitivity; meta instructions sharing prior ordinals can affect boundary reasoning; clobber-vs-value closure semantics are central to later debug emission.
