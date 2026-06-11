# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates.cpp`
Purpose: wide MS template mangling suite for types, cv-qualified types, arrays, function types, integral NTTPs, variadics, template-template params, GUID NTTPs, friend-injected definitions, `__int128` on x64, C++20 float/subobject/member-pointer NTTPs, and array decay edge cases. Key symbols include `Class`, `BoolTemplate`, `IntTemplate`, `UUIDType*`, `VariadicClass`, `Thing`, and several `f(...)` overloads gated by `__cplusplus`. Integration role: main regression bed for general MS template argument serialization. Risk: many intentionally ambiguous or collision-prone cases live here, especially C++20 pointer/subobject NTTPs.
