# Research: sources/llvm-project/clang/test/PCH/dllexport-default-arg-closure.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/dllexport-default-arg-closure.cpp`
Purpose: MS ABI codegen regression ensuring a dllexported class with a defaulted constructor argument emits the default-constructor closure thunk correctly through PCH. Important symbols are `struct __declspec(dllexport) Foo { enum E { E0 } e; Foo(E e = E0) : e(e) {} };` and the checked symbol `??_FFoo@@...`. Dependencies/integration: MS ABI constructor closure emission and PCH codegen. Risk/study note: ABI-mangling sensitive.
