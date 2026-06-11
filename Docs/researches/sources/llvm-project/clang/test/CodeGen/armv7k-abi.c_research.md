# Research: sources/llvm-project/clang/test/CodeGen/armv7k-abi.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/armv7k-abi.c`
Purpose: ABI coverage for `thumbv7k-apple-watchos2.0` with `-target-abi aapcs16`; it checks datalayout, HFA handling, small-vs-large struct passing/return, and vector `va_arg` alignment. Important symbols are `HFA`, `BigHFA`, `BigStruct`, `SmallStruct*`, and `test_va_arg_vec`; dependencies are `<arm_neon.h>` and LLVM’s pointer-mask/alignment intrinsics. Integration role is Clang ARM ABI IRGen; key risks are wrong direct/indirect classification, accidental padding in VFP/HFA coercions, and broken 16-byte vararg vector alignment.
