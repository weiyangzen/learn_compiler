# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-cross-tu.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-cross-tu.cpp`
- Purpose: cross-translation-unit diagnostic test for `[[clang::lifetimebound]]` applied only on a definition instead of the visible declaration in a header.
- Important symbols/config: split-file test producing `cross.h` and `cross.cpp`; `header_param` and `HeaderS::header_this` are declared without the attribute and defined with it.
- Dependencies/integration: depends on cross-TU visibility rules and split-file infrastructure.
- Risks/study notes: the warning message is specifically about caller visibility across TUs; this is about annotation placement hygiene, not lifetime semantics of the body.
