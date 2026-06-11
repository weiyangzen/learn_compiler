# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete-destroying.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-destroying.cpp`
Exercises C++20 destroying delete, where the operator delete takes over destruction and deallocation. `S` checks direct destroying-delete calls with no separate dtor emission, while `V` checks virtual dispatch through the deleting-dtor vtable slot; the main ABI wrinkle is that OGCG elides the empty `destroying_delete_t` tag at the call ABI level while CIR keeps it explicit.
