# Research: sources/llvm-project/clang/test/CodeGenCXX/thiscall-struct-return.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thiscall-struct-return.cpp`
MSVC ABI regression for `thiscall` methods returning aggregates by value on 32-bit Windows. Even small structs that would normally return in registers must use the hidden sret parameter under `thiscall`. Binary compatibility is the main concern.
