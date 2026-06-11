# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Basic.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Basic.h`
Purpose: dense ObjC InstallAPI fixture covering classes, inheritance, properties, ivar visibilities, extensions, categories, hidden visibility, protocol/class name collisions, and availability/deprecation attributes. Important symbols include `Basic1`..`Basic9`, hidden `Basic4_1`/`Basic7`, category/extension methods and properties, protocol `_A`, class `A`, and availability-marked members like `aMethod` and `aProperty`. Dependencies are Foundation stubs and macros like `NS_AVAILABLE`; study note: this file is rich in API-surface edge cases where visibility, property attributes, extension scope, and deprecation metadata all affect emitted interface data.
