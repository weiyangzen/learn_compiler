# Research: sources/llvm-project/clang/test/CodeGen/tbaa-reference.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-reference.cpp`
Purpose: checks that C++ references are modeled like pointer members in TBAA. `B::B` stores the incoming `S&` into member `s`, and `B::get` loads it back; runs compare old/new struct-path mode and pointer-TBAA on/off. Risk is treating reference members as raw untyped pointers and losing member context.
