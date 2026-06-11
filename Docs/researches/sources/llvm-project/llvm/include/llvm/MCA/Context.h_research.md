# Research: sources/llvm-project/llvm/include/llvm/MCA/Context.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Context.h`
MCA `Context` owns simulated hardware units plus references to `MCRegisterInfo` and `MCSubtargetInfo`, and can build default out-of-order or in-order pipelines from `PipelineOptions`, `SourceMgr`, and `CustomBehaviour`. It is orchestration glue for pipeline construction rather than scheduling logic itself.
