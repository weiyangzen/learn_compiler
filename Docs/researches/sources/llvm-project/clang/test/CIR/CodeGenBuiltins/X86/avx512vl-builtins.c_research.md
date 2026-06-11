# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vl-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vl-builtins.c`
Purpose: tests AVX512VL behavior on 128/256-bit gather intrinsics, rotates, lane inserts/shuffles, masked expand/load operations, and compress-store builtins.

Important symbols/configuration: target features are `+avx512f +avx512vl`; checks span CIR, LLVM, and OGCG. Notable constructs are `cir.call_llvm_intrinsic "x86.avx512.mask.gather3*"` variants, `cir.vec.masked_load` with explicit alignment, `masked.compressstore`, and `fshr`-based rotates for XMM/YMM widths.

Dependencies/integration role: depends on `<immintrin.h>` and LLVM masked memory intrinsics. This file is the VL-sized counterpart to `avx512f-builtins.c`, proving that the same conceptual operations lower correctly for reduced vector widths and adjusted mask slicing.

Risks: memory tests are alignment-sensitive and mostly check intrinsic selection rather than full pointer typing; several functions only verify prefix intrinsic names, so operand semantics are less covered than in the shuffle/mask tests; gather intrinsic mnemonics are cryptic and easy to mis-edit.

Study notes: best file for CIR’s explicit masked-load representation: `cir.vec.masked_load align(N)` mirrors LLVM `@llvm.masked.load.*` closely. It also shows how small-width masks are shuffled or truncated to match the actual lane count before use.
