# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins-constrained.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins-constrained.c`
- Purpose: verifies AVX-512DQ integer-to-float conversion intrinsics choose constrained FP IR under strict exception behavior and ordinary `sitofp`/`uitofp` otherwise.
- Configuration: `REQUIRES: x86-registered-target`; dual `RUN:` modes for unconstrained vs `-ffp-exception-behavior=maytrap -DSTRICT=1`; both IR and assembly checked. `#pragma float_control(except, on)` is enabled only in `STRICT` mode to force AST-level strict FP metadata.
- Important symbols: conversion families for signed/unsigned 64-bit integers to `pd`/`ps`, plus masked, maskz, and explicit-rounding variants such as `_mm512_cvtepi64_pd`, `_mm512_cvt_roundepu64_ps`, etc.
- Dependencies: `<immintrin.h>` only. Check prefixes distinguish `UNCONSTRAINED`, `CONSTRAINED`, `COMMON`, `COMMONIR`, and `CHECK-ASM`.
- Integration role: tests Clang’s strict-FP lowering contract: plain conversions become `llvm.experimental.constrained.{sitofp,uitofp}.*` with `round.tonearest` and `fpexcept.strict`, while explicit-rounding intrinsics still route through AVX-512 target intrinsics like `@llvm.x86.avx512.sitofp.round...` / `uitofp.round...`.
- Risks: the test is explicitly guarding against accidental propagation of `fpexcept.maytrap`; it would catch subtle AST-vs-command-line metadata bugs rather than just backend instruction selection bugs.
- Study notes: the key distinction is “semantic FP strictness” vs “instruction-specific rounding control.” Masked variants always add `select`-based merge/zero behavior on top of whichever conversion form is chosen.
