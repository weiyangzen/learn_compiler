# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_avx512_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_avx512_api.c`
- Purpose/config: Tests typed API wrappers for AMX-AVX512 conversion/move-row operations under `+amx-avx512 +avx10.2`. Functions return vector types such as `__m512`, `__m512bh`, `__m512h`, and `__m512i` from `__tile_*` helpers.
- Integration/risks/study notes: Verifies that typed tile objects are cast to `x86_amx` and then lowered to row-conversion intrinsics like `llvm.x86.tcvtrowd2ps.internal` and `llvm.x86.tilemovrow.internal`. This is a clean reference for how AMX tiles interoperate with AVX512 vector results.
