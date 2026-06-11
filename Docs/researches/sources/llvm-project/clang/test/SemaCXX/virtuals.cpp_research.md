# Research: sources/llvm-project/clang/test/SemaCXX/virtuals.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtuals.cpp`
Purpose: validates pure-specifier parsing/semantics, abstract-class misuse, misplaced `virtual`, duplicate `virtual`, friend pure-specifier rejection, and a crash regression around defaulted destructor typoing. Important symbols are `A`, `B`, `rdar9670557::X`, `pr8264::Test`, `issue63503::Derived`, and `VirtualFriend`; integration role is general virtual-function parsing and abstract-type enforcement. Study note: this file mixes parser diagnostics and semantic diagnostics, so many tests guard recovery behavior as much as correctness.
