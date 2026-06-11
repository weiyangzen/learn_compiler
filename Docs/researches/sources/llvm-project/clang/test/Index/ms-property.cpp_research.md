# Research: sources/llvm-project/clang/test/Index/ms-property.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/ms-property.cpp`
MS `__declspec(property)` source-symbol and relation test. `Simple` declares accessors `GetX`/`PutX` and property `propX`; `test()` writes and reads `s.propX`, with checks requiring both property references and implicit `RelCall` edges to the corresponding accessor methods. Integration is extension-specific property modeling rather than ordinary field/member refs.
