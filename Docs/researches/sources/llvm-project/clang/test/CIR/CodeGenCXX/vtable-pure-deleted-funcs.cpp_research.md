# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-pure-deleted-funcs.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-pure-deleted-funcs.cpp`
Purpose: confirms vtable entries for pure virtual and deleted virtual functions use runtime stubs `__cxa_pure_virtual` and `__cxa_deleted_virtual` instead of method bodies. Important symbols are `Struct::f1`, `Struct::f2`, `Struct::f3`, the vtable constant contents, and the corresponding private CIR declarations for the runtime hooks; dependencies are RTTI/vtable emission and the C++ ABI’s required stub entries. Integration role: guards one narrow but semantically important vtable construction rule; risk/study note: deleted virtuals are easy to mishandle because they still need a table slot, just not a callable user definition.
