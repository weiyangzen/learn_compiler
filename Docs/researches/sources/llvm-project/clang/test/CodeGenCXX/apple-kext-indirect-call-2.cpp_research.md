# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call-2.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call-2.cpp`
- Purpose: Apple kext codegen regression for qualified virtual calls that must use specific vtable symbols instead of direct calls or the dynamic vptr.
- Key points: `FUNC`, `FUNC1`, `FUNC2`, and `FUNC3` call `A::abc`, `Base::abc`, `Derived2::efg`, and `D2::abc` through loaded function pointers from the qualified class vtables; vtables are checked for expected layout. Risks/study notes: this behavior is specific to kext mode and affects which vtables/functions must be emitted in the TU.
