# Research: sources/llvm-project/llvm/lib/Frontend/CMakeLists.txt

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/CMakeLists.txt`
- Top-level frontend library aggregator for this subtree.
- Unconditionally adds subdirectories for `Atomic`, `Directive`, `Driver`, `HLSL`, `OpenACC`, `OpenMP`, and `Offloading`.
- Integration role: controls which frontend helper libraries become part of the LLVM build; this file is the entry point tying the provided subset into the overall frontend layer.
