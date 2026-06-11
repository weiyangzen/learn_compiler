# Research: sources/llvm-project/clang/test/PCH/delayed-template-with-pragma-pack.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/delayed-template-with-pragma-pack.cpp`
Purpose: regression that delayed template parsing preserves `#pragma pack` stack semantics inside a function template through PCH. Important symbols are template `function<I>()`, several local packed structs, `#pragma pack(push/pop, slot1)`, and `consume(sizeof(...))` calls checked in IR. Dependencies/integration: Windows/MSVC target, delayed parsing, local pragma state inside templates, and codegen. Risk/study note: template body deferral must not lose pragma stack mutations.
