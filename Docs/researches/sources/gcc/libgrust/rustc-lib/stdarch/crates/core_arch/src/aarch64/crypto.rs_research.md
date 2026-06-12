# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/crypto.rs

## Purpose
Implements AArch64 crypto intrinsics for AES, SHA-1, and SHA-256 operations by wrapping LLVM intrinsics, and includes feature-gated tests that verify both numerical behavior and instruction selection.

## Important APIs/data structures
- Imported vector types: `uint8x16_t`, `uint32x4_t`
- External LLVM intrinsics for:
  - AES round/mix operations: `aese`, `aesd`, `aesmc`, `aesimc`
  - SHA-1 helpers: `sha1h`, `sha1c`, `sha1m`, `sha1p`, `sha1su0`, `sha1su1`
  - SHA-256 helpers: `sha256h`, `sha256h2`, `sha256su0`, `sha256su1`
- Public unsafe wrappers like `vaeseq_u8`, `vsha1cq_u32`, `vsha256su1q_u32`
- Test support via `assert_instr`, `simd_test`, and `mem::transmute`

## Control flow
The production portion is a flat set of `#[inline]`, `#[target_feature(enable = "crypto")]` wrappers, each forwarding directly to one external LLVM intrinsic. The test module then constructs vector inputs, transmutes between portable SIMD helper types and ABI vector types, invokes the intrinsic wrappers under `simd_test(enable = "crypto")`, and compares the resulting vectors or scalars against exact expected values.

## Dependencies
- Depends on the AArch64 `crypto` target feature and precise LLVM intrinsic names.
- Uses vector types from `crate::core_arch::arm` and test-only helpers from `stdarch_test`.

## Integration points
- Re-exported by the parent AArch64 module.
- Closely integrated with the `assert_instr` proc macro and feature-detection test harness.
- Provides architecture-specific building blocks likely surfaced through `core::arch::aarch64`.

## Risks
- Wrapper signatures and transmute-heavy tests are brittle with respect to ABI/layout assumptions.
- Crypto intrinsics are backend-sensitive; codegen or LLVM naming changes can break both build and tests.
- Exact expected vector outputs make the tests high fidelity but unforgiving.

## Test/build signals
- Strong combined signal from `assert_instr` plus runtime `simd_test` cases covering every exported wrapper in the file.
