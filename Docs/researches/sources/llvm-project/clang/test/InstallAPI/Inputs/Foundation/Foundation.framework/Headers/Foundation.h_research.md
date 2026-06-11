# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Foundation/Foundation.framework/Headers/Foundation.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Foundation/Foundation.framework/Headers/Foundation.h`
Purpose: minimal fake Foundation surface for InstallAPI tests. Important symbols/macros are `NSObject`, `NSManagedObject`, `NSSet`, `BOOL`, and availability helpers `NS_AVAILABLE`, `NS_UNAVAILABLE`, `NS_DEPRECATED_MAC`; these enable downstream ObjC headers to express inheritance, properties, categories, and availability without the real SDK. Integration role: stubbed ABI surface, so macro spelling directly matters for generated API metadata.
