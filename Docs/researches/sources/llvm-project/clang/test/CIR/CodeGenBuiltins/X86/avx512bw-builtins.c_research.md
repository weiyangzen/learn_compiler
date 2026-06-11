# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512bw-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512bw-builtins.c`
Purpose: broad CIR/LLVM codegen coverage for AVX512BW mask and shuffle intrinsics, especially `__mmask32/__mmask64` helpers, unpack/shuffle builtins, sign-bit mask extraction, narrowing converts, and byte-align operations.

Important symbols/configuration: `RUN` lines exercise C and C++, CIR emission, CIR-to-LLVM emission, and legacy Clang codegen (`OGCG`) under `+avx512bw`; `-ffreestanding`, `-flax-vector-conversions=none`, and `-Wsign-conversion` keep builtin lowering explicit and strict. Core patterns are `cir.cast bitcast`, `cir.vec.shuffle`, `cir.{and,or,xor,not}`, `cir.call_llvm_intrinsic`, and FileCheck labels per wrapper function.

Dependencies/integration role: depends only on `<immintrin.h>` and LLVM intrinsic names such as `llvm.x86.avx512.kadd.{d,q}` / `ktest{c,z}.{d,q}`. It acts as a conformance bridge between user intrinsics, CIR canonical vector ops, and the expected final LLVM IR.

Risks: heavily brittle to exact shuffle masks and vector lane counts; out-of-range shift tests intentionally distinguish CIR/LLVM temporary-store behavior from optimized legacy IR `ret 0`; comments explicitly rely on helper inlining for `kmov`, so future non-inlined wrappers could invalidate assumptions.

Study notes: this file shows the main lowering strategy for mask types as “scalar integer <-> `<N x i1>` bitcast”, with logical ops staying in vector mask form and result predicates often materialized via compare-to-zero/all-ones. It is also a good reference for how CIR models masked selects via `cir.vec.ternary` and how pack/unpack intrinsics become layered `shufflevector` sequences.
