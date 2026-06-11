# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/DynamicType.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/DynamicType.h`
Purpose: state API for storing/querying dynamic type and dynamic-cast information of regions and class-object symbols. Important functions include `getDynamicTypeInfo`, `setDynamicTypeInfo`, class-object variants, cast-info access/update, dead-data cleanup, and JSON printing. Integration role is devirtualization and runtime-type refinement across analysis states; study note: this header is purely state-access plumbing, with semantics depending on `DynamicTypeInfo`, `DynamicCastInfo`, and the state trait implementations not shown here.
