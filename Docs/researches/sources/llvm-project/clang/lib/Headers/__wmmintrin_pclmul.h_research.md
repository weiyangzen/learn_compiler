# Research: sources/llvm-project/clang/lib/Headers/__wmmintrin_pclmul.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__wmmintrin_pclmul.h`
- Purpose: exposes carry-less multiplication intrinsic for PCLMULQDQ.
- Important symbols: macro `_mm_clmulepi64_si128(X, Y, I)` mapping to `__builtin_ia32_pclmulqdq128`.
- Dependencies/integration: must be included through `<wmmintrin.h>` and operates on `__m128i`.
- Risks/study notes: immediate operand `I` encodes lane selection, so misuse is easy; as a macro, argument typing/casting is visible and immediate-constant behavior is preserved.
