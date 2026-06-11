# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchAsmPrinter.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchAsmPrinter.cpp`
Assembly printer from `MachineInstr` to GAS-style LoongArch assembly / MC stream. It verifies instruction predicates, applies generated pseudo lowering (`LoongArchGenMCPseudoLowering.inc`), special-cases `STATEPOINT` and patchable-function opcodes, formats inline asm operands (`z`, `u`, `w` modifiers), emits XRay sleds, and optionally emits a `.discard.tablejump_annotate` ELF section correlating jump instructions to jump tables. Dependencies include `AsmPrinter`, LoongArch MC printer metadata, machine-function info, and ELF/MC streamer facilities; risks are incomplete operand formatting paths (`llvm_unreachable` for unsupported types), ad hoc inline-asm modifier support, and keeping emitted call/jump patterns consistent with backend pseudo expansion.
