# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512fp16-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512fp16-builtins.c`
Purpose: tests AVX512FP16-specific undefined-half-vector intrinsics, half reductions (`add/mul/max/min`), and FP16 `fpclass` mask operations.

Important symbols/configuration: `RUN` lines use `+avx512fp16` for CIR/LLVM and both C/C++ legacy codegen. Key checked operations are `cir.call_llvm_intrinsic "vector.reduce.{fadd,fmul,fmax,fmin}"`, wrapper calls marked `{nobuiltin, nobuiltins = [...]}`, and `llvm.x86.avx512fp16.fpclass.ph.512`.

Dependencies/integration role: depends on `<immintrin.h>` and CIR support for native `!cir.f16`/half vectors. Integration-wise this is the dedicated testbed for CIR’s FP16 scalar/vector semantics, especially reduction intrinsics that are not just target-specific x86 calls.

Risks: reductions are verified mostly by intrinsic selection, not by flags/fast-math policy beyond what appears in OGCG; “undefined” intrinsics again expect zero-like behavior; wrapper-call checks make these tests sensitive to frontend inlining decisions.

Study notes: useful for seeing where CIR uses generic LLVM reduction intrinsics instead of x86 intrinsics. FP16 `fpclass` follows the same mask-pack pattern as FP32/FP64 files, just at `__mmask32` width.
