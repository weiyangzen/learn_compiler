# Research: sources/llvm-project/clang/test/Modules/explicitly-specialized-template.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicitly-specialized-template.cpp`
Purpose: verifies an exported module template can use a non-exported explicit specialization (`foo<int>`) internally, while importers still cannot name `foo<int>` directly. Role: reachability vs visibility regression for explicitly specialized templates. Risk: good example of “usable indirectly, not name-visible.”
