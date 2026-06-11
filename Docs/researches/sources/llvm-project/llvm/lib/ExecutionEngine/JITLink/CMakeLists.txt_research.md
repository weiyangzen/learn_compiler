# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CMakeLists.txt

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CMakeLists.txt`
Build script for the `LLVMJITLink` component. It tablegens `COFFOptions.inc` from `COFFOptions.td`, compiles generic linker support plus format- and architecture-specific files, and links against `BinaryFormat`, `Object`, `Option`, `OrcTargetProcess`, `Support`, and `TargetParser` plus several private LLVM libraries. Integration role: assembles the cross-format JIT linker pipeline and makes COFF option parsing part of the build. Study note: the source list shows the design split clearly into generic graph/linker code, per-format graph builders, and per-arch relocation/link passes.
