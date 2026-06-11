# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/BasicValueFactory.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/BasicValueFactory.cpp`
- Purpose: allocator/interning layer for persistent analyzer values: `APSInt`s, `CompoundValData`, lazy compound values, pointer-to-member descriptors, and persistent `SVal` tuples.
- Important symbols: `CompoundValData::Profile`, `LazyCompoundValData::Profile`, `PointerToMemberData::Profile`, `BasicValueFactory::~BasicValueFactory`, `getValue`, `getCompoundValData`, `getLazyCompoundValData`, `getPointerToMemberData`, `accumCXXBase`, `evalAPSInt`, `getPersistentSValWithData`, `getPersistentSValPair`.
- Dependencies: LLVM folding sets and immutable lists, analyzer `SVal`/`StoreRef`/region types, AST cast path info for member-pointer adjustments.
- Integration role: low-level canonicalization service used throughout path-sensitive analysis so equal abstract values share storage and identity.
- Risks: manual destructor cleanup is necessary because arena-allocated `APSInt` nodes never get normal destruction; member-pointer cast accumulation has a FIXME for reinterpret-cast correctness; arithmetic helpers return `nullopt` on UB-like cases such as divide-by-zero or oversized shifts.
- Study notes: `accumCXXBase` treats `CK_DerivedToBaseMemberPointer` as removal of matching base-specifier path components and asserts the stored base list has no repeated elements; persistent `SVal` containers are lazily allocated.
