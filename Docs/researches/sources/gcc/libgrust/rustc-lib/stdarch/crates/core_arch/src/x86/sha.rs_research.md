# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/sha.rs

## Purpose
This file implements the Intel SHA extension intrinsics for SHA-1 and SHA-256 message schedule and round operations on 128-bit packed integer vectors.

## Important APIs/Data Structures
- SHA-1 helpers: `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1rnds4_epu32`.
- SHA-256 helpers: `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`, `_mm_sha256rnds2_epu32`.
- Shared data type: `__m128i`, converted to internal `i32x4` lanes through `as_i32x4()`.
- LLVM bindings exist for every hardware primitive.

## Control Flow
- Most wrappers transmute `__m128i` into `i32x4`, call the corresponding LLVM intrinsic, then transmute back.
- `_mm_sha1rnds4_epu32` is the only immediate-driven API; it uses `constify_imm2!` to select one of four logic/constant modes.
- No Rust-side hashing logic is implemented; all cryptographic round behavior is delegated to the CPU instruction.

## Dependencies
- `crate::core_arch::{simd::*, x86::*}` and `mem::transmute`.
- Shared x86 immediate macro support for `_mm_sha1rnds4_epu32`.
- `stdarch_test::{assert_instr, simd_test}`.
- LLVM SHA symbols such as `llvm.x86.sha1msg1` and `llvm.x86.sha256rnds2`.

## Integration Points
- Re-exported through `x86/mod.rs`.
- Relies on the internal vector conversion helpers defined in `mod.rs`.
- Intended to be used by higher-level cryptographic implementations that already manage message scheduling and state layout.

## Risks
- The wrappers assume exact lane ordering and representation compatibility between `__m128i` and `i32x4`.
- `_mm_sha1rnds4_epu32` depends on correct compile-time immediate handling for the `func` selector.
- The module is small, but cryptographic instruction wrappers are sensitive to any accidental lane-order or transmute mistake.

## Test/Build Signals
- `assert_instr` coverage exists for every public wrapper, including the immediate form.
- `simd_test(enable = "sha")` cases validate fixed expected outputs for all SHA-1 and SHA-256 helpers using concrete vector constants.
