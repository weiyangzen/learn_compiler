# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/bswap.rs

## Purpose
This file provides the `_bswap` intrinsic for reversing byte order in a 32-bit integer.

## Important APIs/Data Structures
- `_bswap(x: i32) -> i32` is the only public API.
- It uses Rust's `swap_bytes()` on `i32` rather than an explicit LLVM binding.

## Control Flow
- The implementation is a single expression: `x.swap_bytes()`.
- There is no branching, memory access, or target-feature gating.

## Dependencies
- `stdarch_test::assert_instr` in tests to ensure `bswap` code generation.
- No dependency on shared x86 vector types or LLVM intrinsic declarations.

## Integration Points
- Re-exported by `x86/mod.rs`.
- Serves as a scalar utility intrinsic alongside more architecture-specific modules, but it is implemented with ordinary Rust integer operations.

## Risks
- Behavior is simple and low risk, but code generation still relies on the backend honoring the `assert_instr(bswap)` expectation.
- The API is `unsafe` only because it follows the intrinsic module convention; the body itself has no obvious memory or feature hazards.

## Test/Build Signals
- A unit test checks two representative byte-swap cases, including zero.
- `assert_instr(bswap)` verifies the expected instruction shape in test builds.
