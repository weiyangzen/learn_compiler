# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/crc.rs

## Purpose
Exposes AArch64 CRC32 and CRC32-C quadword intrinsics as Rust functions and verifies both codegen and runtime behavior under the `crc` target feature.

## Important APIs/data structures
- External LLVM intrinsics:
  - `llvm.aarch64.crc32x`
  - `llvm.aarch64.crc32cx`
- Public wrappers:
  - `__crc32d(crc: u32, data: u64) -> u32`
  - `__crc32cd(crc: u32, data: u64) -> u32`
- Test support:
  - `#[cfg_attr(test, assert_instr(...))]`
  - `stdarch_test::simd_test`

## Control flow
The production path is extremely thin: each public unsafe wrapper is `#[inline]`, gated with `#[target_feature(enable = "crc")]`, and directly forwards to the matching LLVM intrinsic declaration. The `tests` module then runs feature-gated runtime assertions against known input/output pairs for both wrappers.

## Dependencies
- Depends on LLVM intrinsic symbol names and the `crc` target feature.
- Uses `stdarch_test` for codegen and runtime feature-gated testing.

## Integration points
- Re-exported through the surrounding AArch64 module tree.
- Participates in the `assert_instr` testing infrastructure to verify emitted instructions.

## Risks
- Any mismatch between Rust wrapper signatures and LLVM intrinsic expectations would be catastrophic.
- Because wrappers are minimal, most risk lies in target-feature gating and backend codegen fidelity.

## Test/build signals
- Dual signal: runtime tests validate semantics, while `assert_instr` validates codegen shape.
