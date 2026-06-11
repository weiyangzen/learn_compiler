# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITRemovableCode/LLJITRemovableCode.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITRemovableCode/LLJITRemovableCode.cpp`
Demonstrates ORCv2 resource management: create `LLJIT`, create a `JITDylib`, add modules under the default tracker and explicit trackers, then transfer, remove, clear, and finally remove the whole `JITDylib`. The key symbols are `ResourceTrackerSP`, `JD.clear()`, and `removeJITDylib`; study this as the ownership/lifetime model for unloadable JIT code, with the main risk being that symbols/JITDylibs become invalid after removal and the example reports via `dbgs()` only.
