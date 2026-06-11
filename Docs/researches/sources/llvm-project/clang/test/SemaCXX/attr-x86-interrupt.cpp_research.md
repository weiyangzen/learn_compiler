# Research: sources/llvm-project/clang/test/SemaCXX/attr-x86-interrupt.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-x86-interrupt.cpp`
Purpose: x86/x86_64 signature checking for `interrupt`, including required `void` return, allowed parameter shapes, and direct-call prohibition even through templates. This is strongly ABI-relevant and also checks misuse on members and `operator new`.
