# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call-2.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call-2.cpp`
Apple-kext ptrauth test for qualified virtual calls through vtable symbols rather than direct calls, with multiple inheritance and base-qualified dispatch. It checks signed vtable entries and authenticated indirect calls; risk is wrong slot/discriminator selection in kext mode.
