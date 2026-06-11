# Research: sources/llvm-project/clang/test/CodeGenHipStdPar/select-accelerator-code-pass-ordering.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHipStdPar/select-accelerator-code-pass-ordering.cpp`
- Purpose: ensures `HipStdParAcceleratorCodeSelectionPass` runs only post-link, not pre-link LTO.
- Key items: device and non-device `foo/bar`, pass-manager debug output checks.
- Role/risk/study: pass ordering matters because selection before linking would incorrectly prune potentially reachable code.
