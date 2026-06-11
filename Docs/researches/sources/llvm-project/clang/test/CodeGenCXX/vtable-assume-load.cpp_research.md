# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-assume-load.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-assume-load.cpp`
This is the non-address-space counterpart to the previous test: same scenarios (`test1`-`test9`), but with ordinary pointers. It serves as the readable baseline for when Clang may emit post-construction `llvm.assume` on vtable loads and when it must avoid doing so because of `novtable`, external vtables, inline virtuals, or hidden methods.
