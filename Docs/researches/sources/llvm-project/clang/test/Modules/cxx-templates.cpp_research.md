# Research: sources/llvm-project/clang/test/Modules/cxx-templates.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx-templates.cpp`
Purpose: comprehensive module-template regression spanning overload sets, template-parameter kinds, delayed lookup, hidden specializations, merged enums, partial/explicit specializations, implicit special members, alias templates, friend templates, and AST dump checks. Role: one of the core C++ templates/module stress tests. Risks/study notes: many failures are intentionally expected; read comments as a map of module visibility and instantiation rules.
