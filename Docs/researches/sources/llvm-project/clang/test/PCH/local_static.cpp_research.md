# Research: sources/llvm-project/clang/test/PCH/local_static.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/local_static.cpp`
Purpose: codegen regression for mangling of local statics and local template statics across PCH. Important symbols are `test(Bar&)`, local static `s`, and `Bar::f<int>()` referencing local `static const T y = 0;` with checked mangled globals. Dependencies/integration: Itanium mangling for local entities in template contexts. Risk/study note: name mangling stability is ABI-critical.
