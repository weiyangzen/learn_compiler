# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter4/CMakeLists.txt`
Build recipe for `BuildingAJIT-Ch4`. Link components match Chapter3: `Analysis`, `Core`, `ExecutionEngine`, `InstCombine`, `Object`, `OrcJIT`, `RuntimeDyld`, `ScalarOpts`, `Support`, `TransformUtils`, and `native`. Integration role: supplies the binary with both ORC lazy-compilation support and legacy optimization passes used by the chapter’s AST materialization path. Study note: no compile-time flags here; chapter behavior differences live entirely in source.
