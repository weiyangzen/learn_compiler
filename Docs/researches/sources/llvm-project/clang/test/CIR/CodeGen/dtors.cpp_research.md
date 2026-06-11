# Research: sources/llvm-project/clang/test/CIR/CodeGen/dtors.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dtors.cpp`
Wide destructor/lifetime regression file covering temporary destruction, short-circuit expression cleanups, nested-member destruction, base-subobject destruction, condition temporaries, and virtual-base D1 vs D2 semantics. Important symbols are `A/B/C/D/E/F/G/VirtualBase/Derived`; the highest-risk areas are cleanup ordering in `||`/`&&`, reload-after-cleanup behavior, and VTT-driven virtual-base destructor emission.
