# Research: sources/llvm-project/clang/test/Modules/Inputs/AlsoDependsOnModule.framework/Headers/AlsoDependsOnModule.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/AlsoDependsOnModule.framework/Headers/AlsoDependsOnModule.h`
Framework header that `#import`s `<Module/Module.h>` and expects a “treating #import as module import” warning. Role is dependency-edge and diagnostic fixture. Risk/study: content is tiny but module resolution must succeed.
