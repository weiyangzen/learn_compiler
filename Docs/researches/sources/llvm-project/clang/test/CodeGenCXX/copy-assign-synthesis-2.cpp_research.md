# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-2.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-2.cpp`
Forces emission of synthesized `A::operator=` by taking its member-function pointer. The file is tiny but ABI-relevant: if CodeGen decides the symbol is unneeded, downstream uses of the member pointer break.
