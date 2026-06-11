# Research: sources/llvm-project/clang/test/Modules/gmodules-preferred-name-alias.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/gmodules-preferred-name-alias.cpp`
Purpose: debug-info regression ensuring preferred-name aliasing uses `Bar<char>` typedef but underlying type remains `Foo<char>`. Dependency: `gmodules-preferred-name-alias.h`. Role: DWARF preferred-name handling for module types. Risk: metadata shape only.
