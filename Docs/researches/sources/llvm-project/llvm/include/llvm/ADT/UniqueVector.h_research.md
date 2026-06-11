# Research: sources/llvm-project/llvm/include/llvm/ADT/UniqueVector.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/UniqueVector.h`
Purpose: assigns stable 1-based IDs to unique values while preserving insertion order in a backing vector. Important members are `Map` (`std::map<T, unsigned>`), `Vector`, `insert`, `idFor`, and `operator[]`; `T` must support ordering and equality semantics consistent with uniqueness expectations. Integration role: lightweight ID interning for cases where reverse lookup by ID matters more than insertion speed. Risks/study notes: lookup/insertion are `O(log n)`, ID `0` is reserved as “not found”, and `reset()` clears state without changing the 1-based indexing model.
