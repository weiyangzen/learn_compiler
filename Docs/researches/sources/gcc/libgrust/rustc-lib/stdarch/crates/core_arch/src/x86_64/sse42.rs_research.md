# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/sse42.rs

## Purpose
This file exposes the 64-bit CRC32 accumulation intrinsic for SSE4.2 on `x86_64`.

## Important APIs/Data Structures
The only public API is `_mm_crc32_u64(crc: u64, v: u64) -> u64`. It forwards to the LLVM-linked extern `crc32_64_64`.

## Control Flow
The runtime path is one direct call to the linked intrinsic. The test path invokes the wrapper with fixed inputs and checks the exact accumulated CRC value.

## Dependencies
Implementation depends on `llvm.x86.sse42.crc32.64.64`. Tests use `stdarch_test::{assert_instr, simd_test}` and import the `x86_64` arch namespace for invocation.

## Integration Points
The module is re-exported from `x86_64/mod.rs`. It is a focused extension to the broader SSE4.2 namespace and relies on shared feature-gating patterns used across `core_arch`.

## Risks
Correctness is mostly delegated to LLVM lowering, so the local risks are limited to feature misuse and ABI stability of the linked intrinsic. The narrow test surface means only one known-value example is checked here.

## Test/Build Signals
The export carries `#[target_feature(enable = "sse4.2")]` and `assert_instr(crc32)`. A single `#[simd_test(enable = "sse4.2")]` case provides behavioral confirmation for the wrapper.
