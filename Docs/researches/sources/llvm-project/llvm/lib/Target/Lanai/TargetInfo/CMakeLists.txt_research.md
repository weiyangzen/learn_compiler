# Research: sources/llvm-project/llvm/lib/Target/Lanai/TargetInfo/CMakeLists.txt

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/TargetInfo/CMakeLists.txt`
Purpose: builds the lightweight target-info library `LLVMLanaiInfo`. Important symbols/config: only `LanaiTargetInfo.cpp`; links `MC` and `Support`; added to component `Lanai`. Integration role: supplies the `Target` singleton and triple registration used before full backend initialization. Study note: minimal footprint is normal for LLVM `TargetInfo` libraries.
