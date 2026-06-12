# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/bswap.rs

## Purpose
This file provides the `x86_64` byte-swap intrinsic wrapper `_bswap64`.

## Important APIs/Data Structures
There is one public API, `_bswap64(x: i64) -> i64`. No custom data structures exist; the implementation uses the standard-library integer method `swap_bytes`.

## Control Flow
The function is a single-step wrapper that returns `x.swap_bytes()`. The test module calls the intrinsic with fixed constants and compares exact swapped values.

## Dependencies
Non-test code depends only on the integer primitive API. Test code depends on `stdarch_test::assert_instr` for codegen checking.

## Integration Points
The module is re-exported from `x86_64/mod.rs`, so `_bswap64` becomes part of the public intrinsic namespace. It is a good example of `core_arch` exposing an ISA-branded API even when Rust can express the operation directly.

## Risks
Semantic risk is low because the wrapper delegates to `swap_bytes`, but instruction-selection risk remains: the value of the file is partly that test builds can assert the compiler emits `bswap`.

## Test/Build Signals
The function is annotated with `#[cfg_attr(test, assert_instr(bswap))]`. The local unit test checks both a nontrivial constant and zero, giving minimal but precise behavioral coverage.
