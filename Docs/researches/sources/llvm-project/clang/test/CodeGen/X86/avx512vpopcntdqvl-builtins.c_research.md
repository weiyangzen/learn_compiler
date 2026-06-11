# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdqvl-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdqvl-builtins.c`
Purpose: same popcount validation as above, but for AVX512VL 128/256-bit forms.  
Key symbols/config: `_mm*` and `_mm256*` `popcnt_epi{32,64}` wrappers plus masked variants; exhaustive `TEST_CONSTEXPR` coverage across lane sizes; `RUN:` lines enable `+avx512vpopcntdq +avx512vl`.  
Dependencies/integration: relies on helper matchers for exact lane results; checks `llvm.ctpop` vector widths `v2i64`, `v4i64`, `v4i32`, `v8i32`.  
Risks/study notes: confirms that VL forms are modeled via generic ctpop rather than target-specific custom intrinsics; useful for debugging header constexpr annotations.
