# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-retain.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-retain.cpp`
- Purpose: verifies `retain` plus `used` keep otherwise-discardable functions in `@llvm.used`, including constructors/destructors, merged declarations, and template instantiations.
- Important symbols/config: `X0` ctor/dtor, `X1::Nested::f1`, `merge_decl::func`, and `instantiate_member::S<int>::f` are expected in `@llvm.used`; `f0` lacks `used` and should not appear.
- Dependencies/integration: interacts with emission of inline/linkonce entities and global dead stripping metadata.
- Risks: distinction between `retain` alone and `used, retain` is central; this file suggests `retain` alone may be insufficient for emission if nothing else instantiates the symbol. Good reference for linker-retention semantics in Clang IR.
