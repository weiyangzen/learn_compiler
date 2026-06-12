# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/macros.rs

## Purpose
This file defines utility macros that support the rest of `core_arch`. Its two main responsibilities are converting runtime-looking immediate arguments into compile-time macro expansions and standardizing SIMD wrapper type declarations.

## Important APIs/Data Structures
- `constify_imm8!` maps an expression to one of 256 concrete macro invocations after masking to 8 bits.
- `constify_imm5!` appears twice:
  - once documented for immediate range `0:31`
  - once documented for immediate range `-16:15`
  - both implementations mask with `0b1_1111` and dispatch to `0..31`
- `constify_imm4!` and `constify_imm3!` provide the same pattern for smaller immediate domains.
- `types!` expands concise SIMD type declarations into `#[repr(simd)]`, `Copy`, `Clone`, `Debug` public structs with `non_camel_case_types` allowed.

## Control Flow
- All `constify_*` macros use `match` on a masked immediate expression and then invoke a second macro with a literal immediate.
- The masking behavior means the macros normalize inputs by truncation rather than rejecting invalid values at expansion time.
- `types!` is a pure structural macro: it consumes repeated `pub struct` declarations and emits standardized vector type definitions with the crate’s expected attributes.

## Dependencies
- The file is self-contained and does not import other modules.
- It depends on the rest of the crate to supply the expansion macros or declarations passed into these utility macros.

## Integration Points
- Architecture modules use `constify_*` to bridge Rust function parameters and the backend requirement that many SIMD immediates be compile-time constants.
- `types!` is directly used by vector-heavy modules such as the ARM NEON implementation to declare architecture-specific SIMD newtypes with consistent traits and layout annotations.
- Because these are macros, they shape API implementation patterns across the entire crate rather than serving one architecture only.

## Risks
- The duplicate `constify_imm5!` name is a maintenance hazard. Even if accepted by the current macro resolution model, having two differently documented definitions with the same name is easy to misread and can obscure which semantics a caller is actually relying on.
- Masking immediates instead of validating them can silently wrap bad inputs into a different legal constant. That is useful for code generation patterns but risky if callers assume range checking.
- `types!` depends on nightly SIMD representation support via `#[repr(simd)]`, so it inherits the crate’s broader compiler-coupling risk.

## Test/Build Signals
- The file has no direct runtime tests; its validation is indirect through every architecture module that expands these macros.
- Repeated `#[allow(unused)]` annotations signal that these macros are meant to be widely available even when individual targets do not use every helper.
- The exhaustive `match` arms in `constify_imm8!` and the smaller constify macros show that codegen determinism is prioritized over compactness.
