# Research: sources/llvm-project/clang/test/CIR/CodeGen/initializer-list-size-cleanup.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/initializer-list-size-cleanup.cpp`
- Purpose: regression around initializer-list construction plus cleanup, specifically ensuring the `len` field is stored correctly in a cleanup-wrapped path.
- Important symbols: custom `std::initializer_list<T>`, `Elem`, `Container`, `build_container`.
- Dependencies/integration: checks that inside `cir.cleanup.scope`, CIR still writes `len = 3` to the second member.
- Risks/study notes: narrow by design; it is guarding a placement/order bug rather than full initializer_list lowering.
