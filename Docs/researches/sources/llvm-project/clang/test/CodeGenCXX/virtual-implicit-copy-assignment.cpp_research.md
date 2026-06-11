# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-copy-assignment.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-copy-assignment.cpp`
This test checks that an implicitly generated virtual copy-assignment override for `D : B` is installed in `D`’s vtable and emitted as linkonce_odr. It is small but ABI-relevant because copy assignment participates in virtual dispatch here.
