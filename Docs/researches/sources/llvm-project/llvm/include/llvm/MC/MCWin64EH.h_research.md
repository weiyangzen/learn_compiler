# Research: sources/llvm-project/llvm/include/llvm/MC/MCWin64EH.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWin64EH.h`
Win64 EH helpers provide named constructors mapping high-level unwind actions to `WinEH::Instruction` opcodes and three unwind-emitter subclasses for x64/ARM/ARM64. The visible risk is encoded threshold logic in helpers like `Alloc` and `Save*`, where opcode choice depends on size/offset cutoffs.
