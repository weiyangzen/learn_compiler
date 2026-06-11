# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-virtual-dtor-call.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-virtual-dtor-call.cpp`
- Purpose: Apple kext regression for qualified virtual destructor calls and template-base destructor emission.
- Key points: `DELETE(B1*)` and `B1::D0` must dispatch via loaded dtor entries from `_ZTV2B1`; `f(SubTempl<int>*)` qualified-calls `Templ::~Templ()`, forcing template vtable slots and declarations for deleting destructors. Risks/study notes: destructor dispatch is split across `D1`/`D0` entries, which is the ABI detail under test.
