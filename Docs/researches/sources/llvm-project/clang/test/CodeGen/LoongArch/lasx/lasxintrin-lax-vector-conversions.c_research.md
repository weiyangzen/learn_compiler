# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/lasxintrin-lax-vector-conversions.c

Source group: `group-005167-6565ce284be0`
Grouped report: `Docs/researches/groups/group-005167-6565ce284be0_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/lasxintrin-lax-vector-conversions.c`
- Purpose: broad syntax-only conformance test that LASX intrinsic macros type-check without implicit vector conversions, even under `-flax-vector-conversions=none`.
- Important symbols/config: `#include <lasxintrin.h>` supplies `__m256i`, `__m256`, `__m256d`, and vector typedefs like `v32i8`, `v16u16`, `v4f64`. Hundreds of small wrappers call `__lasx_*` intrinsics with literal immediates and direct typed arguments. `RUN:` lines vary `-target-feature +lasx`, `-flax-vector-conversions=none`, and `-fno-signed-char`.
- Dependencies: LASX intrinsic header design, builtin signatures exposed through macros, Clang vector type compatibility rules.
- Integration role: acts as an ABI/type-surface regression suite for the header layer, checking that the public intrinsic API matches the builtin signatures exactly enough to compile under strict conversion rules.
- Risks: `-fsyntax-only` means it validates interface shape only. It does not check generated IR, constant encoding, runtime semantics, or immediate-range diagnostics.
- Study notes: coverage spans shifts, bit operations, loads/stores, lane insert/extract, narrowing/widening, saturating variants, scalar transfers, and float/vector forms. The repeated wrappers are intentional: each one isolates a single header entry point’s parameter and return types.
