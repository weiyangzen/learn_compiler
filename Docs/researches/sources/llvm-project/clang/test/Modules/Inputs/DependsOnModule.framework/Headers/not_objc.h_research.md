# Research: sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_objc.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_objc.h`
Declares `int NSObject;`, intentionally colliding with ObjC naming conventions. Role is non-ObjC mode fixture. Risk/study: inclusion in ObjC contexts would be problematic by design.
