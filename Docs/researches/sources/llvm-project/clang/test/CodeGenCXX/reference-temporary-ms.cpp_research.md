# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-ms.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-ms.cpp`
MS ABI test that an exported reference variable (`Exported`) does not force the backing lifetime-extended temporary to be `dllexport`. The important symbols are the reference global and its synthesized `?$RT1@...` temporary; this guards storage-class propagation bugs.
