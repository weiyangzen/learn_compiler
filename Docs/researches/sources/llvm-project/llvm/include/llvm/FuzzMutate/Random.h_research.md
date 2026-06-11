# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/Random.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/Random.h`
- Purpose: generic random-sampling utilities used by fuzz mutation code.
- Important symbols: `uniform<T>(Gen, Min, Max)`, `uniform<T>(Gen)`, `ReservoirSampler`, and `makeSampler` overloads.
- Dependencies: `<random>`, `std::uniform_int_distribution`, `std::numeric_limits`; `raw_ostream` is included but not used in the visible header.
- Integration role: `ReservoirSampler` supports weighted single-choice selection from ranges with unknown size, matching common mutator needs when traversing IR.
- Risks: `TotalWeight` is `uint64_t` and can theoretically overflow under extreme accumulation; `Selection` requires default construction/assignment of `T`; callers must not dereference empty samplers.
- Study notes: the weighted reservoir rule is `uniform(1, TotalWeight) <= Weight`. The helper overload set makes it easy to start empty, from a range, or from one weighted item.
