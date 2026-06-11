# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-this-nullable.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-this-nullable.cpp`
Purpose: checks `this` adjustment and IR parameter attributes for multiple inheritance virtual calls, specifically ensuring no over-strong `nonnull`/`dereferenceable` assumptions are attached to adjusted `this` pointers. Important symbols are `Left`, `Right`, `ChildNoOverride`, `ChildOverride`, `call_right_no_override`, and `call_right_override`. Integration role: protects virtual-call lowering when the call site must adjust to a secondary base subobject; risk is optimizer-unsound attributes or incorrect caller-side adjustment, and study should compare the no-override secondary-base dispatch with the override case that still passes a plain `noundef` adjusted pointer.
