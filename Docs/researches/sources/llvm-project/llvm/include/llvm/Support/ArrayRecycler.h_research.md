# Research: sources/llvm-project/llvm/include/llvm/Support/ArrayRecycler.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ArrayRecycler.h`
Implements recycling of fixed-capacity power-of-two arrays allocated from LLVM allocators, using per-capacity freelists. Important pieces are `ArrayRecycler<T, Align>`, its `Capacity` mini-type, and allocator-aware `clear/allocate/deallocate`; it depends on `Allocator.h`, `MathExtras`, and sanitizer hooks. Risks are strict size/alignment assumptions (`T` must fit freelist node), capacity bookkeeping by bucket index, and the expectation that clients call `clear()` before destruction.
