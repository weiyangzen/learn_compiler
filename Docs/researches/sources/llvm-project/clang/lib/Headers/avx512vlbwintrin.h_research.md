# Research: sources/llvm-project/clang/lib/Headers/avx512vlbwintrin.h

Source group: `group-004928-14be62b7545c`
Grouped report: `Docs/researches/groups/group-004928-14be62b7545c_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlbwintrin.h`

- Purpose: user-facing Clang intrinsic header for AVX-512VL+AVX-512BW, focused on 128-bit and 256-bit byte/word integer operations with AVX-512 mask semantics.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128` / `__DEFAULT_FN_ATTRS256` attach `__target__("avx512vl,avx512bw")`, `__always_inline__`, `__nodebug__`, and minimum vector width; C++11+ gets `constexpr` variants. Direct inclusion is blocked unless reached through `immintrin.h`.
- Core API surface: large families of compare-mask macros (`_mm*_cmp*_mask`, `_mm*_mask_cmp*_mask`) built on `__builtin_ia32_cmp*` / `ucmp*`; masked arithmetic/select wrappers (`_mm*_mask_add/sub/mullo/...`); pack/packus/abs/min/max/avg/shuffle/unpack/permutation helpers; narrowing and widening conversions; masked loads/stores for 8-bit and 16-bit lanes; mask/vector conversion helpers; horizontal reductions via `__builtin_reduce_*`.
- Dependencies visible here: relies heavily on preexisting SIMD types and intrinsics such as `__m128i`, `__m256i`, `_mm_add_epi8`, `_mm256_shuffle_epi8`, `_mm_setzero_si128`, plus Clang builtins like `__builtin_ia32_selectb/selectw/selectd/selectq_*`, `__builtin_convertvector`, `__builtin_shufflevector`, and `__builtin_reduce_*`.
- Integration role: this header is a thin front-end veneer translating Intel intrinsic names into Clang builtins and/or compositions of lower-level intrinsics. Masked forms consistently implement AVX-512 passthrough and zeroing behavior by selecting between computed lanes and `__W` / zero vectors.
- Risks and subtleties: mask widths track result lane count, not input bit width, so some 256-bit APIs legitimately use `__mmask8` or `__mmask16`; immediate-control macros such as compare predicates and shuffle/align controls depend on caller-supplied constants; narrowing conversions split into plain truncating, signed-saturating, and unsigned-saturating variants with materially different semantics; load/store helpers use packed `__may_alias__` structs, so ABI expectations depend on Clang’s vector type layout.
- Study notes: the file is mostly repetitive codegen scaffolding. Useful patterns to recognize are `selectb` for 8-bit lane masking, `selectw` for 16-bit lane masking, “mask” vs “maskz” conventions, and reduction helpers that first materialize neutral elements into masked-off lanes before calling `__builtin_reduce_*`.
