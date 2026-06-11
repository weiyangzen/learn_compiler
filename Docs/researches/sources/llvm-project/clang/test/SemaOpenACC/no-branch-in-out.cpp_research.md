# Research: sources/llvm-project/clang/test/SemaOpenACC/no-branch-in-out.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/no-branch-in-out.cpp`
C++ control-flow safety coverage, paralleling the C file but adding lambda-return nonissues, exceptions, template instantiation, and catch blocks. It confirms `throw` and `rethrow` escaping a compute construct are illegal, while locally handled exceptions are allowed, and it reproduces break/continue/Duff’s-device cases for both `parallel` and `parallel loop`. This is the main C++-specific boundary test for branch and exception escape analysis inside OpenACC regions.
