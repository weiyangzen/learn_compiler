# Research: sources/llvm-project/clang/lib/Headers/avx2intrin.h

Source group: `group-004925-746a872ae73e`
Grouped report: `Docs/researches/groups/group-004925-746a872ae73e_research.md`

## `sources/llvm-project/clang/lib/Headers/avx2intrin.h`
Purpose: this header is Clang’s AVX2 public intrinsic surface for integer/vector operations. It must be included via `<immintrin.h>`, and it maps Intel-style intrinsic names onto Clang vector expressions and x86-specific builtins under `__target__("avx2")`.

Important symbols/configuration: `__DEFAULT_FN_ATTRS256` and `__DEFAULT_FN_ATTRS128` force always-inline, suppress debug info, require AVX2 codegen, and set minimum vector width. The file mixes `static __inline__` functions with macro wrappers for immediate-operand instructions such as `_mm256_alignr_epi8`, `_mm256_shuffle_epi32`, `_mm256_blend_epi16`, and the gather family. Visible intrinsic groups include arithmetic/saturating ops, compares, min/max, lane-local shuffles/unpacks, sign/zero extension converts, variable/fixed shifts, masked load/store, stream load, broadcasts, permutes, and AVX2 gather APIs.

Dependencies: it relies heavily on Clang builtins such as `__builtin_ia32_*`, `__builtin_elementwise_*`, `__builtin_convertvector`, and `__builtin_shufflevector`, plus vector typedefs and helper intrinsics defined elsewhere through `<immintrin.h>` (`__m128i`, `__m256i`, `__m256`, `__m256d`, `_mm256_setzero_*`, `_mm_undefined_*`, compare helpers used by gather wrappers). The code also depends on Clang’s internal vector element types like `__v32qi`, `__v16hi`, `__v8si`, `__v4di`.

Integration role: this is ABI-relevant compiler header glue. It defines the source-level contract that user code sees, while steering Clang toward either exact target builtins or generic vector IR patterns. Many wrappers preserve Intel lane semantics explicitly, especially 128-bit-lane-local shuffles/permutations inside 256-bit registers.

Risks: many intrinsics require literal immediates but are exposed as macros, so misuse may fail late or generate poor diagnostics. Several operations are lane-local despite 256-bit operands, which is easy to misunderstand. Signedness matters: the file contains explicit comments/workarounds where plain `char` vector types could be signed or unsigned. Memory-sensitive APIs have sharp edges: `_mm256_stream_load_si256` requires 32-byte alignment, gather scales must be 1/2/4/8, and masked loads/stores preserve or zero elements based on top bits of mask lanes. Because functions carry `__target__("avx2")`, including them in generic code can create feature-fragmented codegen.

Study notes: treat the header as a taxonomy of how Clang implements intrinsics: pure vector operators for simple ops, elementwise builtins for saturating/abs/min/max/popcount-like behavior, and `__builtin_ia32_*` for instructions with strict x86 semantics. Pay attention to comments describing per-lane behavior and to wrappers around gathers/masks, since those show how higher-level Intel APIs are assembled from lower-level Clang primitives.
