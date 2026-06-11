# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-bases.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-bases.cpp`
This file covers constructor aliasing (`C1` -> `C2`), VTT-taking base constructors for virtual inheritance, duplicate virtual-base construction avoidance (`PR6251`), and alignment differences when constructing virtual versus nonvirtual base subobjects. `virtualBaseAlignment::B`/`C` show that the same field store can have different alignment in base and complete ctors. Risk is double construction or misaligned stores in virtual-inheritance layouts.
