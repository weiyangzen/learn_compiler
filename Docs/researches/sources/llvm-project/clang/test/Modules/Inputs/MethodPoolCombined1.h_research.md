# Research: sources/llvm-project/clang/test/Modules/Inputs/MethodPoolCombined1.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolCombined1.h`
Imports `MethodPoolString1` and declares `A -stringValue`; role is combined-method-pool fixture with imported selectors. Risk/study: `stringValue` overlap is the interesting bit.
