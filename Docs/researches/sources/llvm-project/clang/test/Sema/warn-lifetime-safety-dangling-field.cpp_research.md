# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-field.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-field.cpp`
- Purpose: validates warnings when references/views/pointers escape into object fields during construction or member mutation and outlive the source object.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; covers constructor init lists, assignment in bodies, moved-from params, base-class fields, callable wrappers, and `std::make_unique` TU analysis.
- Dependencies/integration: checks both direct field writes and constructor/member-function patterns; uses `expected` and `tu` verify modes.
- Risks/study notes: several FIXME blocks show missing support for nested field-of-field escapes; ordering of members (`owned` before `view`) is intentionally used to demonstrate safe vs unsafe construction.
