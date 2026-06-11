# Research: sources/llvm-project/clang/test/PCH/Inputs/arc.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/arc.h`
Purpose: Objective-C ARC PCH fixture for CoreFoundation bridging. Important symbols are CF typedefs, ARC-sensitive `BRIDGE` macro using `__has_feature(objc_arc)`, and `array0`/`array1` typedefs that force bridge casts in unevaluated `sizeof`. Dependencies/integration: ARC semantic analysis, ObjC type bridging, and PCH persistence of feature-driven macros/types. Risk/study note: especially useful because bridge casts in unevaluated contexts historically serialize poorly.
