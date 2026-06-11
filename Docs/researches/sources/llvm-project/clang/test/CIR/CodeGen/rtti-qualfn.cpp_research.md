# Research: sources/llvm-project/clang/test/CIR/CodeGen/rtti-qualfn.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/rtti-qualfn.cpp`
Purpose: verifies RTTI for throwing a pointer to a `noexcept` function, specifically the `PTI_Noexcept` flag in pointer typeinfo. Important symbols are `_ZTIFvvE`, `_ZTIPDoFvvE`, the `i32 64` flag, and the final `__cxa_throw` using that pointer typeinfo. Integration role: this is a focused ABI test for qualified function-pointer RTTI, not general exception lowering. Risks/study notes: the key trap is emitting plain pointer-to-function RTTI without the noexcept qualifier flag.
