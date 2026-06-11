# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-return-adjustment.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-return-adjustment.cpp`
Purpose: exercises vftable layout and thunk generation for covariant-return adjustments in multiple nonvirtual inheritance. Important symbols are the many `foo()` hierarchies across `test1`–`test7` and `pr20444`, with dump output explicitly listing return and sometimes `this` adjustments for each slot. Integration role: this is the vtable-layout side of covariant thunk ABI support, complementing codegen-thunk files; risk is wrong number/order of table entries or missed trivial thunks, and study should track how added inheritance depth multiplies visible entries for one final overrider.
