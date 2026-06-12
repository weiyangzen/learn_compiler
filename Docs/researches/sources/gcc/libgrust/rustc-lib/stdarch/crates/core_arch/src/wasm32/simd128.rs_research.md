# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/wasm32/simd128.rs

## Purpose
This file is the main WebAssembly SIMD128 intrinsic implementation for `core_arch`. It defines the wasm-specific `v128` type and a large unstable API surface for loads, stores, constants, shuffles, lane operations, comparisons, bitwise logic, integer arithmetic, floating-point arithmetic, narrowing/widening conversions, and numeric conversions.

## Important APIs/Data Structures
- `types!` defines `pub struct v128(i32, i32, i32, i32)`, the public wasm SIMD carrier type.
- `v128Ext` is an internal trait for reinterpreting `v128` as internal lane types such as `u8x16`, `i16x8`, `i32x4`, `i64x2`, `f32x4`, and `f64x2`.
- The foreign bindings cover wasm-specific intrinsics like `llvm.wasm.anytrue.*`, `llvm.wasm.alltrue.*`, `llvm.wasm.bitselect.v16i8`, `llvm.wasm.swizzle`, `llvm.wasm.narrow.*`, `llvm.wasm.widen.*`, and generic LLVM math helpers like `llvm.sqrt.v4f32`.
- Representative public API families:
  - Memory/vector construction: `v128_load`, `v128_store`, `i8x16_const`, `f64x2_const`, `*_load*_s`, `*_load*_u`, `*_load_splat`, `*_splat`
  - Lane manipulation: `*_extract_lane`, `*_replace_lane`
  - Shuffle and rearrangement: `v8x16_shuffle`, `v16x8_shuffle`, `v32x4_shuffle`, `v64x2_shuffle`, `v8x16_swizzle`
  - Comparisons: `i8x16_eq`, `i16x8_lt_u`, `i32x4_ge_s`, `f32x4_lt`, `f64x2_ge`
  - Bitwise logic: `v128_not`, `v128_and`, `v128_andnot`, `v128_or`, `v128_xor`, `v128_bitselect`
  - Integer and float arithmetic: `i8x16_add_saturate_s`, `i16x8_mul`, `i64x2_mul`, `f32x4_div`, `f64x2_sqrt`
  - Conversions: `i32x4_trunc_sat_f32x4_s`, `f32x4_convert_i32x4_u`

## Control Flow
- Most public functions are thin `#[target_feature(enable = "simd128")]` wrappers that reinterpret `v128` into an internal SIMD lane type, call a `simd_llvm` intrinsic or wasm-specific LLVM intrinsic, and transmute back to `v128`.
- Const-generic shuffle and lane APIs move some validation and selection to compile time by requiring lane indices as const parameters.
- Several construction helpers implement behavior directly in Rust, such as splat loads reading one scalar and building a vector literal.
- The module uses a mixed strategy: generic SIMD operations from `simd_llvm` for common arithmetic/comparisons, and wasm-specific foreign intrinsics for operations that are unique to the target or missing from the generic set.
- The local `tests` module is macro-heavy, generating large families of behavioral tests for splats, extract/replace, unary/binary ops, boolean reductions, and conversions.

## Dependencies
- Uses `crate::core_arch::simd::*` for the internal lane types.
- Uses `crate::core_arch::simd_llvm::*` for shuffles, casts, comparisons, arithmetic, and bitwise operations.
- Uses `crate::mem::transmute`, `crate::ptr`, and `crate::marker::Sized`.
- Test-only dependency is `stdarch_test::assert_instr`; the local tests use ordinary `#[test]` macros rather than `simd_test`.

## Integration Points
- Re-exported from `wasm32/mod.rs`, making it the main unstable SIMD API for wasm32.
- Shares the same internal SIMD type system as `simd.rs`, which keeps wasm `v128` interoperable with the crate’s generic lane representations.
- Interacts with the compiler backend more directly than most modules because many operations are pure codegen wrappers with specific expected wasm instruction names.

## Risks
- The surface is large and almost entirely `unsafe`, with extensive `transmute` use and raw pointer loads/stores.
- The entire module is `#![unstable(feature = "wasm_simd", issue = "74372")]`, so callers and maintainers should expect interface and implementation churn.
- Several comments note LLVM support gaps, for example missing or partially unsupported instruction assertions for some operations like integer `abs`, bitmask helpers, and `i64x2.mul`.
- Because many functions are one-to-one wrappers, correctness is tightly coupled to LLVM intrinsic naming and backend lowering behavior.

## Test/Build Signals
- This file has very strong instruction-level validation: hundreds of `assert_instr` annotations cover load/store, lane ops, arithmetic, logic, comparisons, and conversions.
- The embedded `tests` module is large and macro-driven, with plain `#[test]` coverage for many operation families.
- Build availability depends on `#[target_feature(enable = "simd128")]`, and the module itself is unstable at the feature level.
