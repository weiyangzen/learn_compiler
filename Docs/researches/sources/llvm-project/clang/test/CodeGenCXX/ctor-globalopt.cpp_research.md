# Research: sources/llvm-project/clang/test/CodeGenCXX/ctor-globalopt.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-globalopt.cpp`
Integration test that Clang’s IR for a simple global `B b;` lets LLVM `globalopt` eliminate the static constructor after optimization. Key classes are `A` and `B`; the study note is that the file is less about Clang semantics and more about keeping emitted IR optimizer-friendly.
