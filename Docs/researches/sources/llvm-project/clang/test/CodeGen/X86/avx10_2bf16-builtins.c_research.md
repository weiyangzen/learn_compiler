# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2bf16-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2bf16-builtins.c`
- Purpose: broad AVX10.2 BF16 builtin coverage for construction, casts, loads/stores, lane moves, arithmetic, comparisons, classification, transcendental-ish helpers, and FMA families, with some `constexpr` validation.
- Important symbols/configuration:
  - Constructors/casts: `_mm*_setzero_pbh`, `_mm*_set*_pbh`, `_mm*_cast*`, `_mm256_castbf16128_pbh256`, `_mm256_zextbf16128_pbh256`.
  - Memory/moves: `_mm*_load*_pbh`, `_mm*_store*_pbh`, `_mm_move_sbh`, `_mm_mask*_move_sbh`.
  - Data ops: `_mm*_add/sub/mul/div/max/min_pbh`, `_mm*_permutex*`, `_mm*_cmp*_mask`, `_mm*_fpclass_pbh_mask`.
  - Math helpers: `_mm*_scalef/rcp/getexp/rsqrt/reduce/roundscale/getmant/sqrt_pbh`, `_mm*_fmadd/fmsub/fnmadd/fnmsub_pbh`.
  - Constexpr harness: `TEST_CONSTEXPR(...)` via `"builtin_test_helpers.h"`.
- Dependencies: `<immintrin.h>` plus `"builtin_test_helpers.h"`. Run lines cover `x86_64` and `i386`, `-Werror`, and repeat with `-fexperimental-new-constant-interpreter`.
- Integration role: this is effectively a header-to-IR contract test for BF16 vector APIs. It proves whether builtins lower to generic IR (`fadd`, `fcmp`, `llvm.sqrt`, `llvm.fma`) or AVX10-specific intrinsics (`vmaxbf16`, `fpclass`, `scalef`, `getmant`, etc.), and also checks compile-time evaluability for selected wrappers.
- Risks: coverage is very wide but shallow per builtin; many checks only look for a representative IR opcode or intrinsic name, not full semantics. Mask behavior is sometimes verified via `select`, sometimes only indirectly. The file is 128/256-bit focused; no 512-bit BF16 coverage appears here.
- Study notes: `__m128bh`/`__m256bh` are represented as `<8 x bfloat>` / `<16 x bfloat>`. Simple arithmetic lowers to ordinary LLVM BF16 vector ops, while compare predicate tests explicitly document how `_CMP_*` immediates map to `fcmp` conditions.
