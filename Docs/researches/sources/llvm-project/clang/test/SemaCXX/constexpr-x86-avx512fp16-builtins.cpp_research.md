# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-x86-avx512fp16-builtins.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-avx512fp16-builtins.cpp`
Purpose: constexpr sema coverage for AVX-512 FP16 scalar min/max and round-mask builtins with `+avx512fp16`. Key data types are `__m128h`, `__v8hf`, `_Float16`, and FP16 builtins such as `__builtin_nanf16` / `__builtin_inff16`; the tests distinguish valid rounding mode `4` from rejected `8` and `12`, and reject NaN, infinities, and denormals during constant evaluation. Integration is the FP16 analogue of the AVX-512F tests; study this beside the `avx512f` file to see how half-precision strict-eval rules are surfaced.
