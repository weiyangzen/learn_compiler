# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdq-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdq-builtins.c`
Purpose: tests AVX512VPOPCNTDQ 512-bit popcount intrinsics, including masked forms and constant evaluation.  
Key symbols/config: `_mm512_{mask,maskz,}popcnt_epi{32,64}` wrappers; `TEST_CONSTEXPR` uses signed test vectors to pin bitcount semantics; `RUN:` lines also cover `-fexperimental-new-constant-interpreter`.  
Dependencies/integration: `<immintrin.h>` plus `builtin_test_helpers.h`; IR should use `llvm.ctpop.v16i32` / `v8i64` with `select` for masked variants.  
Risks/study notes: good reference for how signed integer lanes are treated as raw bit patterns for popcount; constant-interpreter parity is explicitly required.
