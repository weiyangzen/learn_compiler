# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete-array-throwing-dtor.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array-throwing-dtor.cpp`
Detailed before/after CXX ABI lowering test for `delete[]` when the element destructor may throw. It proves `cir.delete_array` expands into cookie reads, reverse destruction loops, EH cleanup loops, terminate-on-second-throw behavior, and a final sized delete call; this is one of the highest-risk control-flow/ABI tests in the set.
