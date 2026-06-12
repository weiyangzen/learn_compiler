# Research: sources/llvm-project/cross-project-tests/intrinsic-header-tests/wasm_simd128.c

## Purpose

`wasm_simd128.c` is a broad code-generation test for `<wasm_simd128.h>`. It verifies that WebAssembly SIMD, relaxed SIMD, and FP16 intrinsics compile cleanly and lower to expected wasm assembly mnemonics.

## Important APIs/Data Structures

- The test uses `v128_t` and numerous `wasm_*` intrinsic functions from `wasm_simd128.h`.
- Covered operations include vector loads/stores, lane loads/stores, splats, lane replacement, arithmetic, comparisons, conversions, relaxed operations, and half-precision related intrinsics.
- FileCheck labels associate each C wrapper function with expected assembly.

## Control Flow

The RUN line compiles the whole file with `%clang -O2 -S -target wasm32-unknown-unknown -msimd128 -mrelaxed-simd -mfp16 -Wcast-qual -Werror` and streams assembly to FileCheck. Each wrapper function returns or stores the result of one or a small group of intrinsics.

## Dependencies

It requires the WebAssembly registered target, clang, the wasm SIMD intrinsic header, and backend support for the requested target features. `-Werror` makes header warning regressions test failures.

## Integration Points

The file ties clang's public wasm intrinsic header to LLVM WebAssembly instruction selection and assembly printing. It also exercises the local intrinsic-header lit gate and the global target feature detection from `lit.cfg.py`.

## Risks

Because this is a large assembly-pattern test, mnemonic changes, optimization changes, or intrinsic signature updates can create many failures. Immediate lane indexes and alignment annotations in FileCheck patterns are particularly sensitive.

## Test/Build Signals

A pass requires no diagnostics and FileCheck matches for every labeled wrapper. The strongest signal is that the intrinsic names map to the exact wasm SIMD instructions under `-O2` with all enabled feature flags.
