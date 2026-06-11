# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-dynamic-cast-exact.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-dynamic-cast-exact.cpp`
Optimized exact-`dynamic_cast` coverage with signed vptrs: direct cast, adjusted cast, multi-base cast, and provably invalid cast. Key classes are `C`, `D`, `L`, and `M`; this is where ptrauth interacts with RTTI fast paths and subobject adjustments.
