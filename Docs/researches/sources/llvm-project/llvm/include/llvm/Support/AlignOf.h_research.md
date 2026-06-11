# Research: sources/llvm-project/llvm/include/llvm/Support/AlignOf.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AlignOf.h`
Provides `AlignedCharArrayUnion<T, Ts...>`, a compile-time buffer sized and aligned for the largest listed type. It depends only on `<algorithm>` and is a low-level utility for placement-new storage in ADTs and allocators. Study note: alignment is computed via `std::max({alignof(...)...})` as a GCC 7.5 workaround instead of `alignas(Ts...)`.
