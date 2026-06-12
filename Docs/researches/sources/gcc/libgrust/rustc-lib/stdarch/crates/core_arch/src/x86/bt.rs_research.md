# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/bt.rs

## Purpose
This file exposes bit-test intrinsics that operate directly on memory-backed `i32` values through inline x86 assembly. It covers read-only bit test plus set, reset, and complement variants.

## Important APIs/Data Structures
- `_bittest(p: *const i32, b: i32) -> u8`
- `_bittestandset(p: *mut i32, b: i32) -> u8`
- `_bittestandreset(p: *mut i32, b: i32) -> u8`
- `_bittestandcomplement(p: *mut i32, b: i32) -> u8`
- All four APIs return the prior carry-flag result as `u8`.

## Control Flow
- Each function uses `llvm_asm!` with one x86 instruction (`btl`, `btsl`, `btrl`, or `btcl`) followed by `setc`.
- The mutable forms mark memory operands as `+*m` so the assembly both reads and writes the pointed-to integer.
- No Rust branching is present; control stays inside the instruction sequence.

## Dependencies
- `stdarch_test::assert_instr` for instruction checks.
- Plain `#[test]` coverage rather than `simd_test`, because these operations are not target-feature gated.
- Shared import path `crate::core_arch::x86::*` only for test visibility and module placement.

## Integration Points
- Re-exported by `x86/mod.rs`.
- Marked `#[unstable(feature = "simd_x86_bittest", issue = "59414")]`, so this file is part of the unstable x86 API surface rather than the stable intrinsic set.
- Interacts directly with caller-provided memory, unlike most pure-register wrappers in this directory.

## Risks
- Uses deprecated-style `llvm_asm!`, which is fragile compared with modern `asm!` and can become a maintenance issue.
- Raw pointers are dereferenced by assembly, so alignment, validity, and aliasing are fully caller-managed.
- Side effects are hidden inside assembly and clobber flags and memory, which makes refactoring riskier than the LLVM-intrinsic wrappers.

## Test/Build Signals
- Each function has an `assert_instr` annotation for the intended bit-test instruction.
- Unit tests cover read-only and mutating semantics by repeatedly probing the same bit positions and checking state transitions.
