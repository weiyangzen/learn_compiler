# Research: sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h`
Includes `SubFramework/Other.h` and defines `float *sub_framework;`; models umbrella-to-leaf subframework exposure. Risk/study: public include chain is the important part.
