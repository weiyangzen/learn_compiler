# Research: sources/llvm-project/clang/lib/Headers/wasm_simd128.h

Source group: `group-004942-63a052cfac33`
Grouped report: `Docs/researches/groups/group-004942-63a052cfac33_research.md`

## `sources/llvm-project/clang/lib/Headers/wasm_simd128.h`
- Purpose: large public WebAssembly SIMD header defining the `v128_t` type and a wide intrinsic surface for core SIMD, relaxed SIMD, deprecated aliases, and FP16 SIMD.
- Important symbols/configuration: `v128_t` is the user-facing 128-bit vector type; internal lane types (`__i8x16`, `__u16x8`, `__f32x4`, `__f16x8`, etc.) back the implementation. Attribute bundles gate features: `__DEFAULT_FN_ATTRS` uses `target("simd128")`, `__RELAXED_FN_ATTRS` uses `target("relaxed-simd")`, and `__FP16_FN_ATTRS` uses `target("fp16")`. `__REQUIRE_CONSTANT` enforces compile-time lane/shuffle/immediate operands.
- Dependencies: includes `<stdbool.h>` and `<stdint.h>`; heavily uses Clang builtins such as `__builtin_wasm_*`, `__builtin_convertvector`, `__builtin_shufflevector`, and elementwise builtins for saturating math/min/max/popcount.
- Integration role: this is the main C/C++ portability layer from source code to Wasm SIMD instructions. It also preserves compatibility with older spellings through deprecated wrappers/macros.
- Risks/study notes: the header mixes pure vector expressions, builtin calls, and packed/may-alias structs for UB-free unaligned loads/stores. Constant-lane APIs rely on compile-time diagnostics rather than runtime checks. The visible file covers many operation families: loads/stores, splats, extract/replace, comparisons, bitwise ops, integer/floating arithmetic, widening/narrowing, pairwise/extmul, shuffle/swizzle, relaxed SIMD, deprecated names, and FP16 support gated further by `__wasm_fp16__`.
