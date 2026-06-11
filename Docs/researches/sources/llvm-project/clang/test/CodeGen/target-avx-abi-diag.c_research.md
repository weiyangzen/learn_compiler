# Research: sources/llvm-project/clang/test/CodeGen/target-avx-abi-diag.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-avx-abi-diag.c`
Purpose: diagnostic test for ABI-changing AVX/AVX512 vector parameters when target features are missing. `call_warn` expects warnings when neither side is attributed, `call_errors` expects errors when only the callee is feature-attributed, and `call_avx256_ok`/`call_avx512_ok2` are the non-diagnostic control cases. Risk is ABI warnings/errors being under- or over-emitted.
