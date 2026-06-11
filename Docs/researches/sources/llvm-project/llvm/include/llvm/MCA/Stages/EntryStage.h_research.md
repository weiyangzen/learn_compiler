# Research: sources/llvm-project/llvm/include/llvm/MCA/Stages/EntryStage.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Stages/EntryStage.h`
Purpose: first pipeline stage that pulls sequential instructions from `SourceMgr` and hands them downstream. Important symbols: `CurrentInstruction`, owned `Instructions`, `SM`, `NumRetired`, and `getNextInstruction`. Dependencies: `SourceMgr.h`, `Stage.h`, `SmallVector`. Integration role: provides the program-order feed and likely tracks completion for streamed instruction ownership. Risks/study notes: ownership and retirement coupling matter here because the stage stores `unique_ptr<Instruction>` while also emitting `InstRef` handles downstream.
