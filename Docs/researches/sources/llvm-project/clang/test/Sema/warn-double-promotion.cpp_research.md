# Research: sources/llvm-project/clang/test/Sema/warn-double-promotion.cpp

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-double-promotion.cpp`
- Purpose: C++ counterpart for `-Wdouble-promotion`, focusing on explicit cast syntax forms, constructors, templates, and member initializer lists.
- Important symbols: `LongDouble` alias, explicit `static_cast`/brace/function-style forms, `ConstructWithDouble`, `ConstructWithLongDouble`, template `ReturnTFrom*`, and initializer-list structs.
- Dependencies/integration: checks that explicit conversions in C++ suppress the warning while implicit direct/braced initialization still triggers it.
- Risks/study notes: this file is especially useful for studying how the warning interacts with template instantiation notes and constructor overload resolution.
