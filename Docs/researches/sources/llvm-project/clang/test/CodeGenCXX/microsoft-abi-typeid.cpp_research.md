# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-typeid.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-typeid.cpp`
Purpose: verifies `typeid` lowering for static types, dynamic polymorphic types, null checks, virtual-base adjustments, and EH funclet compatibility. Important symbols are `test0_typeid` through `test6_typeid`, `__RTtypeid`, emitted `??_R0...` type descriptors, and `PR26329::f` showing a `typeid(poly)` call inside a catch funclet. Integration role: this binds C++ RTTI queries to MS runtime entry points and correct object adjustment before dynamic lookup; risk is wrong virtual-base adjustment or missing null-object diagnostics, and study should focus on `typeid(*fn())` as the dynamic case versus plain static `typeid(T)` returns.
