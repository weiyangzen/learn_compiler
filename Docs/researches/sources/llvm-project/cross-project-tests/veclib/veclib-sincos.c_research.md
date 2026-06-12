# Research: sources/llvm-project/cross-project-tests/veclib/veclib-sincos.c

## Purpose

`veclib-sincos.c` checks that clang's loop vectorizer emits the expected vector-library calls for `sincos` on AArch64 when `-fveclib=ArmPL` or `-fveclib=SLEEF` is selected.

## Important APIs/Data Structures

- The source declares scalar `void sincos(double, double *, double *)`.
- `vectorize_sincos` loops over arrays and calls `sincos` for each element.
- FileCheck expects `armpl_vcexpiq_f64` for ArmPL and `_ZGVnN2vl8l8_sincos` for SLEEF.

## Control Flow

Two RUN lines compile the same source to AArch64 assembly at `-O2 -fno-math-errno`, once for ArmPL and once for SLEEF, and pipe output to FileCheck with library-specific prefixes.

## Dependencies

It requires clang, the AArch64 registered target, vectorizer support for `sincos`, and the compiler's veclib call mapping. It does not link against the actual libraries because it only checks assembly.

## Integration Points

The test connects frontend `-fveclib` options, math-call recognition, loop vectorization, and AArch64 assembly emission. It is gated by the veclib local config and its own `aarch64-registered-target` requirement.

## Risks

Vectorization decisions can change with optimization heuristics, math semantics, or veclib mappings. The expected symbol names are ABI contracts and may need updates if the mapping changes intentionally.

## Test/Build Signals

A pass requires both compiler invocations to emit the expected vector function names twice. Absence of those symbols indicates missed vectorization or incorrect veclib lowering.
