# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-virtual-dtor-call.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-virtual-dtor-call.cpp`
Qualified virtual destructor counterpart to the prior kext tests. It validates signed vtable destructor entries, deleting-destructor dispatch, and template base destructor instantiation requirements; risk is destructor slot selection or missing template symbols.
