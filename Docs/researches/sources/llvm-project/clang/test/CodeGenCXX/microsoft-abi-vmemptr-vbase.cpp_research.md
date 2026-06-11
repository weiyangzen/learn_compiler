# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-vbase.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-vbase.cpp`
Purpose: checks encoding of a virtual member-function pointer for a class with a virtual base. Important symbols are `PR23452::A`, `B : virtual A`, `MemPtr = &B::f`, and the expected global initializer `{ ptr, i32, i32 }` containing the thunk plus adjustment fields. Integration role: validates the data representation, not just the thunk code, for member pointers involving vbases; risk is wrong vbtable-offset field population, and study should interpret the trailing integers as the ABI’s adjustment metadata paired with the virtual thunk symbol.
