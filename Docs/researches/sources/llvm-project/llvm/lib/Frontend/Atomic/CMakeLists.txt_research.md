# Research: sources/llvm-project/llvm/lib/Frontend/Atomic/CMakeLists.txt

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/Atomic/CMakeLists.txt`
- Defines `LLVMFrontendAtomic` as an LLVM component library built from `Atomic.cpp`.
- Exposes headers under `llvm/Frontend/Atomic`.
- Declares build-time deps on `LLVMAnalysis` and `LLVMTargetParser`, and link-time component deps on `Core`, `Support`, and `Analysis`.
- Integration role: this is the build registration point that makes the atomic frontend helper library available to the wider LLVM build graph.
