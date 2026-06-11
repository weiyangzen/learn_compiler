# Research: sources/llvm-project/clang/test/DebugInfo/CXX/microsoft-abi-member-pointers.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/microsoft-abi-member-pointers.cpp`
Checks that a Microsoft ABI virtual-member-pointer thunk created for `auto b = &Task::Run;` carries a line-table `!dbg` at the source declaration line. It sits at the ABI/debug-info boundary for MS member pointer lowering, where compiler-generated helper functions are easy to leave unannotated.
