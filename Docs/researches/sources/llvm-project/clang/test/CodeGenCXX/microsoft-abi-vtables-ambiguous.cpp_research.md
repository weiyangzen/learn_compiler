# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-ambiguous.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-ambiguous.cpp`
Purpose: negative test that certain diamond/virtual-base hierarchies with competing covariant-thunk extensions are rejected as “ambiguous vftable component”. Important symbols are `TEST1` and `TEST2`, the expected notes on `foo`/`bar`, and the error on class `D`. Integration role: constrains semantic/vtable-layout analysis before codegen, ensuring Clang diagnoses impossible MS ABI table composition rather than emitting broken tables; risk is under-diagnosis after layout changes, and study note is that the ambiguity arises from appended virtual-base vftable components competing for the same slot.
