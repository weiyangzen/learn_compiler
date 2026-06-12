# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/bt.rs

## Purpose
This file wraps the `bt`, `bts`, `btr`, and `btc` memory-based bit-test instructions for `x86_64`.

## Important APIs/Data Structures
The public APIs are `_bittest64`, `_bittestandset64`, `_bittestandreset64`, and `_bittestandcomplement64`. They operate on raw pointers to `i64` and return a `u8` carry-flag result. There are no custom data structures; the core implementation uses inline `llvm_asm!`.

## Control Flow
Each function declares a result byte, executes one inline-assembly block that performs the instruction and `setc`, then returns the carry-state as `u8`. The mutating variants mark memory as read-write using `"+*m"(p)`. Tests allocate local integers, pass raw pointers, and check both returned flag values and repeated mutation effects.

## Dependencies
This file depends on legacy inline assembly support via `llvm_asm!` and on `stdarch_test::assert_instr` in test builds. Tests import `crate::core_arch::x86_64::*` to invoke the public wrappers through the expected namespace.

## Integration Points
`x86_64/mod.rs` re-exports this module. The unstable feature gate `simd_x86_bittest` shows these APIs are not part of the stable surface yet, so downstream users must opt into the corresponding nightly feature.

## Risks
Pointer-based mutation makes all four APIs inherently unsafe. The assembly uses memory operands and condition codes directly, so compiler support for `llvm_asm!` is a compatibility risk. Because the instructions operate on memory and bit offsets, aliasing and invalid pointers would produce undefined behavior.

## Test/Build Signals
Every function uses `assert_instr` to check instruction selection. The unit tests exercise read-only, set, reset, and complement flows with repeated calls to confirm that state transitions match the instruction semantics.
