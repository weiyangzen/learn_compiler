# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter2/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter2/CMakeLists.txt`
Build recipe for `BuildingAJIT-Ch2`. `LLVM_LINK_COMPONENTS` pulls in `Analysis`, `Core`, `ExecutionEngine`, `InstCombine`, `Object`, `OrcJIT`, `RuntimeDyld`, `ScalarOpts`, `Support`, and `native`, matching the JIT + legacy optimization stack used by this chapter. `add_kaleidoscope_chapter(BuildingAJIT-Ch2 toy.cpp)` integrates it into the shared Kaleidoscope example target tree. Study note: this chapter still uses legacy pass infrastructure, so `TransformUtils` is not yet requested here.
