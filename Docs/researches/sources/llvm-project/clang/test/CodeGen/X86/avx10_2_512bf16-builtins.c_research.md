# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512bf16-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512bf16-builtins.c`
- Purpose: large AVX10.2 BF16 builtin lowering suite for 512-bit packed-bfloat16 operations.
- Configuration: `+avx10.2`, both x86_64 and i386, warning suppression for feature combinations. Checks mix generic IR (`fadd`, `fcmp`, `llvm.sqrt`, `llvm.fma`) with x86-specific AVX10/AVX-512 intrinsics.
- Important symbols: construction/cast helpers (`_mm512_set*`, `_mm512_cast*`, `_mm512_zext*`), memory ops (`load/store*_pbh`), arithmetic/min/max/compare families, permutation helpers, classification/scalef/rcp/getexp/rsqrt/reduce/roundscale/getmant, and fused-multiply-add/sub variants.
- Dependencies: `<immintrin.h>`, BF16 vector types like `__m512bh`, mask types `__mmask32`, and LLVM intrinsics named `llvm.x86.avx10.*` plus standard math intrinsics.
- Integration role: front-end coverage for new AVX10.2 BF16 surface area, especially the split between operations representable as normal vector FP IR and ones requiring target intrinsics.
- Risks/study notes: masked forms repeatedly validate the same select-on-bitmask lowering pattern; compare sections are especially useful because they show BF16 using normal `fcmp` predicate mapping instead of custom compare intrinsics.
