# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch32.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch32.h`
- Purpose: shared AArch32/Thumb relocation, fixup, GOT, and stub utilities. Important symbols are `EdgeKind_aarch32`, `TargetFlags_aarch32`, `ArmConfig`, `FixupInfo*`, `readAddend*`, `applyFixup*`, `GOTBuilder`, `StubsManager_prev7`, and `StubsManager_v7`.
- Dependencies / integration: extends generic `Edge` kinds with ARM/Thumb-specific relocations, decodes encoded addends from instruction bits, and builds indirection / interworking stubs through `visitExistingEdges` passes. Risks and study notes: correctness depends on CPU-arch-derived config, Arm vs Thumb opcode validation, and instruction-set-state switching; the target flag bit budget is tiny (`TargetFlagsType` is 1 bit here).
