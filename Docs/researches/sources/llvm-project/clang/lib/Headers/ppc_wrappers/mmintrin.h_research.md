# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/mmintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/mmintrin.h`
Purpose: PowerPC implementation of MMX intrinsics, primarily by treating `__m64` as an aligned 64-bit scalar and selectively widening into 128-bit AltiVec vectors. Important pieces are the `__m64`/`__m64_union` definitions, no-op `_mm_empty`, scalar conversion helpers, many pack/unpack/add/sub/compare/shift/logical constructors, and extensive `_ARCH_PWR8/_PWR9` fast paths using `vec_*`; the file also falls back to manual union-field elementwise code when vector support is insufficient. Integration role is foundational for higher PPC wrapper headers and for code that still includes MMX-era APIs. Risks/study notes: comments explicitly say this is porting aid, not perfect architectural equivalence; many operations are scalarized or widened, so performance and edge-case behavior can diverge from x86.
