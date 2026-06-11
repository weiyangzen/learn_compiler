# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-eh.cpp

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-eh.cpp`
Purpose: verifies secure hotpatching does not redirect exception-handling metadata or RTTI references. Important symbols are class `Foo`, throwing helper `this_might_throw`, and `this_gets_hotpatched(int)` with a `try`/`catch`. Integration role: ensures hotpatch reference rewriting is limited to eligible code/data and does not corrupt EH tables. Risk/study note: the single `CHECK-NOT` on RTTI symbol reference is the critical regression guard.
