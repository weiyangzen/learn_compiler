# Research: sources/llvm-project/clang/lib/Headers/avx10_2copyintrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2copyintrin.h`
Purpose: tiny header adding AVX10.2 copy/move intrinsics that zero-extend the low 32-bit or low 16-bit portion of an integer vector into a fresh 128-bit vector.

Important symbols/configuration:
- `_mm_move_epi32` uses `__builtin_shufflevector` over `__v4si`.
- `_mm_move_epi16` uses `__builtin_shufflevector` over `__v8hi`.
- Both use `__target__("avx10.2")` via `__DEFAULT_FN_ATTRS128`.

Dependencies/integration:
- Requires `<immintrin.h>` for `__m128i` and `_mm_setzero_si128`.
- These are convenience wrappers for `VMOVD`/`VMOVW`-style semantics expressed as vector shuffles.

Risks:
- Comments have minor spelling errors (“zeoroed”), suggesting this is thin wrapper code rather than deeply validated prose.
- Because implementations are shuffle-based, readers should think in lane terms, not scalar register moves.

Study notes:
- This file is isolated and intentionally minimal; it mainly documents canonical zero-extension semantics for subword copies in the AVX10.2 namespace.
