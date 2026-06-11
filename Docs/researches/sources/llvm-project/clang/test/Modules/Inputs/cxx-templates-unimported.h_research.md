# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-unimported.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-unimported.h`
Defines explicit/partial/member specializations under `hidden_specializations` plus `use_stuff()` instantiations. Role is unimported specialization visibility regression. Risk/study: specializations should remain hidden unless patterns are visible.
