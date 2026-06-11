# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlbw-reduceIntrin.c

Source group: `group-005731-decad369b076`
Grouped report: `Docs/researches/groups/group-005731-decad369b076_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbw-reduceIntrin.c`
- Purpose: CodeGen and constexpr regression test for AVX512VL+AVX512BW integer reduction intrinsics on 128-bit and 256-bit vectors, covering `epi16`/`epi8`, signed/unsigned min/max, and masked forms.
- Configuration: runs under C and C++, `x86_64` and `i386`, with and without `-fno-signed-char`, and again with `-fexperimental-new-constant-interpreter`; all checks are LLVM IR via `FileCheck`.
- Important symbols: `_mm[_256]_reduce_{add,mul,and,or,max,min}_*`, `_mm[_256]_mask_reduce_*`, `TEST_CONSTEXPR(...)`, and expected IR such as `@llvm.vector.reduce.{add,mul,and,or,smax,smin,umax,umin}` plus `select` for mask materialization.
- Dependencies: `#include <immintrin.h>` supplies the intrinsics; `"builtin_test_helpers.h"` supplies constexpr/assertion helpers and vector literal matching.
- Integration role: validates Clang header builtin lowering, mask semantics, and compile-time evaluability for AVX512VL/BW reduce intrinsics rather than instruction selection alone.
- Risks/study notes: masked reductions implicitly depend on correct neutral elements after `select` substitution; signedness-sensitive paths are explicitly stressed for `char`-based reductions; the file is exhaustive on opcode families but only for fixed vector widths exposed by VL.
