# Research: sources/llvm-project/clang/test/Modules/Inputs/NotAModule.framework/Headers/NotAModule.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/NotAModule.framework/Headers/NotAModule.h`
Declares `extern int not_a_module;`; framework header used when directory looks like framework but lacks module setup. Risk/study: external declaration avoids ODR noise.
