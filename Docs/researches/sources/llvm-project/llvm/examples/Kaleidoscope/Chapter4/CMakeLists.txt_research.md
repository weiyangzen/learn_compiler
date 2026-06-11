# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter4/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter4/CMakeLists.txt`
Build recipe for `Kaleidoscope-Ch4`. Link set now includes `ExecutionEngine`, `OrcJIT`, `Passes`, `RuntimeDyld`, `Analysis`, `InstCombine`, `ScalarOpts`, and `native`, matching the introduction of JIT execution plus the new pass manager optimization pipeline. Integration role: moves the non-BuildingAJIT tutorial into executable JIT territory. Study note: `Passes` is newly required because optimization setup now uses `PassBuilder` APIs.
