# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx10_2bf16-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx10_2bf16-builtins.c`
Purpose: analogous bf16 coverage for 128-bit and 256-bit AVX10.2 builtins.

Important symbols/configuration: feature `+avx10.2-256`; tests `_mm_undefined_pbh`, `_mm256_undefined_pbh`, and mask/non-mask fpclass queries for 128/256-bit bf16 vectors. CIR/LLVM patterns mirror the 512-bit file but with `__mmask8`/`__mmask16` and `x86.avx10.fpclass.bf16.{128,256}`.

Dependencies/integration role: extends bf16 mask lowering coverage across multiple vector widths, ensuring consistent handling of builtin wrappers and mask packing.

Risks/study notes: width-specific mask sizes are the main correctness point. Like the 512-bit file, it tests lowering shape, not fpclass numeric semantics.
