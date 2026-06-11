# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/member-function-pointer.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/member-function-pointer.cpp`
Purpose: verifies member-function-pointer invocation under relative vtables. The important lowering is the virtual path: extract `(ptr, adjust)`, adjust `this`, detect virtual via low-bit encoding, then use `llvm.load.relative.i64` from the vtable instead of loading an absolute function pointer. This couples Itanium member-pointer representation with relative slot layout; risk is mis-decoding virtual bits or using absolute loads on relative tables.
