# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-pure-virtual.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-pure-virtual.cpp`
Purpose: specialized layout test for a pure-virtual override in a right-hand nonvirtual base slot without requiring thunks. Important symbols are `A`, pure-virtual `B::g`, overriding `C::g`, and the dumped vftable layout showing `C::g` in `B`’s table. Integration role: complements the no-thunks file by showing pure-virtual status does not alter the this-adjustment/no-thunk rule here; risk is minor but it protects a distinct override source kind, and study note is to compare it directly with the right-base override case in the previous file.
