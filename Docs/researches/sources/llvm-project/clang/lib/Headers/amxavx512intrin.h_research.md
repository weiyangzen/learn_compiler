# Research: sources/llvm-project/clang/lib/Headers/amxavx512intrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxavx512intrin.h`
- Purpose: adds AMX row-move and row-conversion intrinsics that bridge tile data into AVX-512 vector registers.
- Symbols/configuration: requires inclusion through `<immintrin.h>` and only enables on `__x86_64__ && __SSE2__`; `__DEFAULT_FN_ATTRS_AVX512` targets `"amx-avx512,avx10.2"` with 512-bit minimum vector width.
- Dependencies/integration: mixes raw macro intrinsics on `__tile` handles with typed helper/wrapper APIs on `__tile1024i`; depends on AMX tile types from `amxintrin.h` plus AVX-512 vector types like `__m512`, `__m512i`, `__m512bh`, `__m512h`.
- Risks/study notes: row-selection encoding is split between row index and row chunk, so callers must match the documented packing exactly; this header is mostly ABI surface over builtins, with no validation of tile shape or row bounds.
