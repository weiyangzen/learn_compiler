# Research: sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/NotInModule.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/NotInModule.h`
Declares `int not_in_module;`; used when a header exists on disk but should be outside module membership. Risk/study: inclusion policy, not API, matters.
