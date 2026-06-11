# Research: sources/llvm-project/clang/lib/Headers/avxintrin.h

Source group: `group-004931-e2aeb08934c0`
Grouped report: `Docs/researches/groups/group-004931-e2aeb08934c0_research.md`

## `sources/llvm-project/clang/lib/Headers/avxintrin.h`

- Purpose: primary Clang AVX intrinsic header. It defines 256-bit vector/public intrinsic types and maps Intel-style `_mm256_*` / related `_mm_*` names to Clang vector operations and `__builtin_ia32_*` backends.
- Important symbols/configuration: low-level vector typedefs (`__v4df`, `__v8sf`, `__v4di`, unsigned variants), public ABI-facing types (`__m256`, `__m256d`, `__m256i`) plus unaligned `_u` forms, optional `_Float16`/`__bf16` vector types under `__SSE2__`, and default attribute macros using `__target__("avx")` with `__min_vector_width__(128|256)`. It also publishes comparison immediate constants like `_CMP_*`.
- Dependencies: must be included via `<immintrin.h>`; relies on earlier SSE/SSE2 types and helpers visible in this file (`__m128*`, `_mm_loadu_ps`, `_mm_setzero_pd`, `_MM_FROUND_*`), plus Clang builtins such as `__builtin_ia32_*`, `__builtin_shufflevector`, `__builtin_convertvector`, `__builtin_elementwise_sqrt`, and `__builtin_nondeterministic_value`.
- Integration role: this is the compatibility layer between user intrinsics and LLVM/Clang codegen. Simple arithmetic/logical intrinsics are often expressed as native vector operators, while instruction-specific behavior uses builtins. The header also encodes AVX lane semantics for permutes, blends, broadcasts, masked memory ops, insert/extract, casts, and set/load/store helpers.
- Risks and study notes: aligned loads/stores/streams require 32-byte alignment; macro intrinsics for immediates (`_mm256_round_*`, permutes, blends, insert/extract) depend on constant-expression arguments; several constructors/casts intentionally produce undefined upper halves; `__x86_64__` gates 64-bit extract/insert helpers; floating-point compare/rounding behavior is sensitive to NaNs and MXCSR. Good study pattern: compare wrappers implemented with vector syntax versus wrappers that need a dedicated builtin, because that shows which semantics are “just vector math” and which need instruction-accurate lowering.
