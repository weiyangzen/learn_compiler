# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512dq-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512dq-builtins.c`
Purpose: tests AVX512DQ-specific mask arithmetic/logic, `movm/movepi*_mask`, lane insert intrinsics, and `fpclass` mask builtins across CIR, LLVM IR, and legacy codegen.

Important symbols/configuration: `RUN` lines cover C and C++, with one C++ path using `-fno-signed-char`; target feature is `+avx512dq`. Key checked intrinsics include `llvm.x86.avx512.kadd.{b,w}`, `ktest{c,z}.{b,w}`, and `llvm.x86.avx512.fpclass.{pd,ps}.512`; lane insertions are verified as explicit shuffles.

Dependencies/integration role: `<immintrin.h>` provides the wrappers; CIR lowers most logic via bitcasts to `<N x i1>`, vector boolean ops, and direct intrinsic calls. The file validates that mask widths `8/16` map correctly to byte/word forms and that FP classification masks remain vector-mask values until final repacking.

Risks: exact intrinsic spelling and lane-mask widths are easy to regress; C++ signed-char mode can change frontend typing around vector element signedness, so those runs are guarding subtle AST/codegen differences; insert tests depend on immediate constants staying constant-folded into fixed shuffle masks.

Study notes: useful comparison point against `avx512bw` and `avx512f`: DQ covers narrower mask widths and floating-point classification, while preserving the same CIR mask model. The `movepi*_mask` tests clearly show “sign bit extraction == signed compare against zero + bitcast to mask scalar”.
