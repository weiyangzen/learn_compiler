# Research: sources/llvm-project/llvm/include/llvm/ADT/Repeated.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Repeated.h`
- Purpose: immutable random-access range representing `N` copies of a single stored value without materializing `N` elements.
- Key pieces: `RepeatedIterator` carries a pointer to the shared value plus an index and always dereferences to the same object; `Repeated<T>` owns `storage` and `count`, offers random-access iteration, reverse iteration, `size`, `empty`, `value`, and indexed access.
- Dependencies / role / risks: depends on LLVM iterator facade plus standard iterator utilities; good for APIs that want range semantics over repeated values. Risks: iterators assert if compared/subtracted across different `Repeated` ranges, and the type is over-aligned to at least 16 bytes specifically to make `Repeated<T>*` more pointer-union-friendly.
