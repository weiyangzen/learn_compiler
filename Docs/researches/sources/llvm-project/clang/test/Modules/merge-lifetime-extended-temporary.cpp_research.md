# Research: sources/llvm-project/clang/test/Modules/merge-lifetime-extended-temporary.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-lifetime-extended-temporary.cpp`
Purpose/role: verifies lifetime-extended temporaries referenced from merged module definitions stay unified regardless of include order. Important symbols/configuration: conditional include order of `c.h` and `b.h`, then `static_assert(PtrTemp1 == &LETemp)` and `PtrTemp1 == PtrTemp2`. Dependencies/integration: `%S/Inputs/merge-lifetime-extended-temporary`. Risks/study notes: lifetime-extension objects can accidentally duplicate under poor merge behavior.
