# Research: sources/llvm-project/clang/test/CodeGen/arm-mfp8.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mfp8.c`
Purpose: tests frontend IR representation for `mfloat8` vector/scalar types and `__mfp8`, even when the target feature list explicitly disables `fp8`. Key coverage includes ABI shape for `mfloat8x8_t`/`mfloat8x16_t` returns, scalar array storage as `<1 x i8>`, and element extract/insert expressed as integer vector ops, with separate C and C++ name checks. Risk is that evolving FP8 support could change placeholder IR/storage conventions or mangling.
