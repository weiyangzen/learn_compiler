# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/BasicValueFactory.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/BasicValueFactory.h`
Purpose: allocator/interning hub for persistent analyzer values: integers, compound values, lazy compounds, pointer-to-member encodings, and persistent `SVal` pairs. Important symbols are `CompoundValData`, `LazyCompoundValData`, `PointerToMemberData`, `APSIntSetTy`, `getAPSIntType()`, `Convert()`, `evalAPSInt()`, and persistent list factories backed by `BumpPtrAllocator`/`FoldingSet`. Integration role is canonicalizing frequently reused value objects for `ExprEngine`, store, and symbolic evaluation; risks are lifetime coupling to allocator state and subtle type handling for atomics/fixed-point/integer width conversions.
