# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2.c`
- Purpose: broad z14 `-fzvector` codegen regression suite for SystemZ vector builtins, checking both LLVM IR lowering and final mnemonics.
- Important symbols: `test_core`, `test_compare`, `test_integer`, `test_float`; large set of `volatile` globals forces materialized loads/stores across signed/unsigned/bool/FP vector types.
- Configuration: `-target-cpu z14`, `-triple s390x-linux-gnu`, `-O2`, `-fzvector`, `-flax-vector-conversions=none`, with dual `FileCheck` modes for IR and asm.
- Dependencies: `<vecintrin.h>` front-end wrappers, SystemZ-specific LLVM intrinsics such as `llvm.s390.vperm`, `vlbb`, `vfcesbs`, `vmslg`, plus generic IR ops like `extractelement`, `insertelement`, `shufflevector`, `llvm.fma`, `llvm.ctpop`.
- Integration role: validates Clang builtin selection, immediate handling, type overloading, and backend instruction selection for core permute/load/store/compare/bitwise/FP operations.
- Risks: very check-dense and mnemonic-specific, so backend canonicalization changes can break the test even if semantics stay correct; some checks intentionally rely on exact poison/shuffle forms.
- Study notes: useful as a feature map of z14 vector support; read by builtin family rather than top-to-bottom.
