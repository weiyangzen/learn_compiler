# Research: sources/llvm-project/llvm/include/llvm/TextAPI/Record.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/Record.h`
Purpose: defines intermediate record types used while extracting APIs from binaries before conversion to symbol sets/interface files. Important symbols: `RecordLoc`, `RecordLinkage`, base `Record`, `GlobalRecord`, `ObjCIVarRecord`, `ObjCContainerRecord`, `ObjCCategoryRecord`, `ObjCInterfaceRecord`, and `RecordMap`. Dependencies: `MapVector`, `StringRef`, `Symbol.h`, RTTI/casting support. Integration role: richer structural model than plain symbols, especially for Objective-C class/category/ivar relationships. Risks/study notes: `Record` mutability is partly reserved to friend `RecordsSlice`; `ObjCInterfaceRecord` tracks separate linkage for class/metaclass/EHType symbols, so a single logical class may represent multiple symbol exposures.
