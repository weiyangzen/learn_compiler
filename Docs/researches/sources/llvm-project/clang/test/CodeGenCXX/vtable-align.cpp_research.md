# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-align.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-align.cpp`
This is the plain-target alignment baseline for the previous file. It confirms `_ZTV1A` and `_ZTI1A` are aligned to 4 bytes on i386 and 8 bytes on x86_64, with expected Itanium vtable layout. Useful as the minimal vtable layout reference.
