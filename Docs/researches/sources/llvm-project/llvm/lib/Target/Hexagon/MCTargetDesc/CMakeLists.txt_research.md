# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/CMakeLists.txt

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/CMakeLists.txt`
Builds the `LLVMHexagonDesc` component from the MC/assembler description sources and links it against `HexagonInfo`, `MC`, and `Support`. Integration is purely build-time, and the main maintenance risk is manual source list synchronization with the actual directory contents and generated-table dependencies (`HexagonCommonTableGen`).
