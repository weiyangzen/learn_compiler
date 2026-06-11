# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlvbmi2-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvbmi2-builtins.c`
Purpose: large CodeGen coverage for AVX512VL+VBMI2 128/256-bit intrinsics, checking both LLVM IR lowering and `constexpr` folding for compress/expand, masked load/store, and bit-lane shift-double families.  
Key symbols/config: dense `test_*` wrappers around `_mm*`/`_mm256*` intrinsics; `RUN:` lines exercise C/C++, 32/64-bit Darwin, and the experimental constant interpreter; `TEST_CONSTEXPR(...)` validates compile-time semantics via helper matchers.  
Dependencies/integration: depends on `<immintrin.h>` for intrinsics and `builtin_test_helpers.h` for vector equality predicates; verifies lowering to `llvm.x86.avx512.mask.compress/expand.*`, generic `llvm.masked.*load/compressstore`, and `llvm.fshl`/`llvm.fshr`.  
Risks/study notes: this file is the behavioral oracle for many immediate and per-lane variants, so wrong intrinsic headers, bad mask lowering, or constant-eval drift will break many checks at once; note the distinction between masked passthrough, mask-zero, and unmasked forms.
