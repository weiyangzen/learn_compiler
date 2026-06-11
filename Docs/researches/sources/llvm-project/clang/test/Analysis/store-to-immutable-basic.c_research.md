# Research: sources/llvm-project/clang/test/Analysis/store-to-immutable-basic.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/store-to-immutable-basic.c`
- Purpose: basic C coverage for `alpha.core.StoreToImmutable`, ensuring writes through casts/pointers into immutable storage are diagnosed.
- Important config/symbols: `const` globals, locals, arrays, struct members, parameters, pointer parameters, and struct parameters; notes distinguish direct immutable regions from enclosing immutable regions and global read-only storage.
- Dependencies/integration: relies entirely on analyzer region classification, especially whether constness comes from the object itself, an enclosing object, or global storage placement.
- Risks/study notes: negative cases are equally important here: non-const locals/globals/params and `const int *` pointing at mutable data must stay warning-free. The checker is testing semantic immutability, not superficial type qualifiers on the access path.
