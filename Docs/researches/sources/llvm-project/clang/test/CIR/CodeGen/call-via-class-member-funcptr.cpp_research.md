# Research: sources/llvm-project/clang/test/CIR/CodeGen/call-via-class-member-funcptr.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/call-via-class-member-funcptr.cpp`
- Purpose: C++ call lowering through class members that resolve to callable entities.
- Important symbols/config: `F::b()` calling static `A::b(h)` through member `g`; `C::call_indirect` calling through data member reference `inner.indirect_callee_int_ref`.
- Dependencies/integration: exercises CIR `get_member`, loads of function-pointer-like members, and indirect `cir.call` on loaded callee values. Also checks Android/AArch64 C++ ABI triple.
- Risks/study notes: `call_indirect` is the more interesting case because the callable is stored in an object field, not a plain local function pointer.
