# Research: sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-ASM.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-ASM.cpp`
- Purpose: verifies hipstdpar lowers unsupported inline asm to a stub declaration.
- Key items: kernel `foo(int)` containing inline `asm`, check for `@__ASM__hipstdpar_unsupported`.
- Role/risk/study: unsupported constructs are surfaced as helper symbols rather than silently compiled.
