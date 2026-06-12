# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/fxsr.rs

## Purpose
This file exposes `FXSAVE64` and `FXRSTOR64` wrappers for saving and restoring floating-point and SIMD processor state on `x86_64`.

## Important APIs/Data Structures
The public APIs are `_fxsave64(*mut u8)` and `_fxrstor64(*const u8)`. They forward to LLVM-linked externs `fxsave64` and `fxrstor64`. The test module defines a 16-byte-aligned `FxsaveArea { data: [u8; 512] }` plus manual `PartialEq` and `Debug` implementations to compare saved state images.

## Control Flow
Both public functions are thin one-call wrappers. The test flow allocates two aligned save areas, saves state into `a`, restores from `a`, saves again into `b`, and asserts byte-for-byte equality of the two snapshots.

## Dependencies
Implementation depends on LLVM x86 intrinsics `llvm.x86.fxsave64` and `llvm.x86.fxrstor64`. Test code depends on `stdarch_test::simd_test` and the public `x86_64` namespace.

## Integration Points
The module is re-exported through `x86_64/mod.rs`. These functions integrate with low-level context-management use cases where consumers must manage correctly aligned 512-byte buffers and pair save/restore calls with CPU feature checks.

## Risks
The main risk is misuse of the memory contract: the destination/source must be 16-byte aligned and correctly sized. Because the API is raw-pointer based and target-feature gated, invalid buffers or unsupported CPUs yield undefined behavior. The test only checks a save-restore-save round trip, not the semantic contents of each architectural field.

## Test/Build Signals
Both wrappers are annotated with `#[target_feature(enable = "fxsr")]` and instruction assertions. The local `#[simd_test(enable = "fxsr")]` round-trip test gives useful integration coverage for alignment and state persistence.
