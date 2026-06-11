# Research: sources/llvm-project/llvm/include/llvm/Support/TrailingObjects.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/TrailingObjects.h`
Purpose: CRTP utility for classes with trailing variable-length arrays, handling layout, alignment, access, and size calculations. Important symbols are `TrailingObjects<BaseTy, TrailingTys...>`, internal recursive `TrailingObjectsImpl`, `OverloadToken`, `getTrailingObjects*`, `additionalSizeToAlloc`, `totalSizeToAlloc`, `FixedSizeStorage`, and `FixedSizeStorageOwner`. Dependencies include alignment/math helpers, `ArrayRef`, `MutableArrayRef`, and type traits. Integration role: core LLVM memory-layout idiom for compact heap objects with appended arrays. Risks/study notes: `BaseTy` must be `final`; callers must provide `numTrailingObjects` overloads; alignment adjustments across multiple trailing types are nontrivial and handled here, so layout bugs usually come from incorrect counts or misuse of strict vs non-strict accessors.
