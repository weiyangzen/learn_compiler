# Research: sources/llvm-project/clang/test/Analysis/ptr-arith.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/ptr-arith.cpp`
Purpose: C++ coverage for `alpha.core.PointerArithm`, especially cases absent in C: base-class pointer arithmetic, placement new, array-vs-object distinction after custom allocation, and bit-cast interactions. It also keeps a simple symbolic loop (`X::foo/reset`) alive to ensure pointer arithmetic does not break path reasoning.

Important symbols/configuration: dual RUN lines toggle `support-symbolic-integer-casts`; `checkBasicarithmetic`, `checkNew`, and `InitState` cover ordinary object-vs-array warnings; `checkPlacementNew*` and `BumpAlloc` cover placement/slab allocation heuristics; `LValueToRValueBitCast_dumps` and `ptr_arithmetic` verify pointer-as-integer dump forms and no-crash behavior.

Dependencies/integration role: depends on the core analyzer, `debug.ExprInspection`, and the pointer arithmetic checker. It acts as a spec for when the checker should suppress warnings for placement-new arrays and when custom/opaque allocators block precise array/object inference.

Risks/study notes: comments explicitly mark known false negatives, especially placement new into raw `char` arrays and opaque allocators. The most informative contrast is between `checkPlacementNewArrayInObject`/`checkPlacementNewObjectInObject` and their opaque variants.
