# Research: sources/llvm-project/clang/test/CodeGen/builtins-wasm.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-wasm.c`
Purpose: broad WebAssembly CodeGen coverage for Clang builtins, checking lowering of scalar, TLS, exception, atomics, SIMD, relaxed-SIMD, FP16, and reference-type builtins to specific LLVM intrinsics under `wasm32` and `wasm64`. Important symbols/configuration: vector typedefs (`i8x16`..`f64x2`), `__externref_t`, and `RUN` lines that enable feature gates such as `+simd128`, `+relaxed-simd`, `+gc`, `+fp16`; one negative run verifies a hard error when SIMD is missing. Dependencies/integration: relies on WebAssembly target features and FileCheck patterns against `llvm.wasm.*`, generic math intrinsics, and saturating conversion intrinsics; this is a front-end to LLVM-IR contract test, not runtime behavior. Risks/study notes: this file is dense and intentionally redundant; the main study value is mapping each builtin family to its exact intrinsic and noticing which ones are target-feature-gated versus generic LLVM lowering.
