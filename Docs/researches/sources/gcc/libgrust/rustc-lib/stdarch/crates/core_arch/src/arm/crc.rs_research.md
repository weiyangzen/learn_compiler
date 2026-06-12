# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/crc.rs

## Purpose
This file exposes ARM/AArch64 CRC32 and CRC32-C single-round checksum intrinsics over byte, halfword, and word operands.

## Important APIs/Data Structures
- Backend bindings select `llvm.aarch64.crc32*` or `llvm.arm.crc32*` based on target architecture.
- Public APIs:
  - CRC32: `__crc32b`, `__crc32h`, `__crc32w`
  - CRC32-C: `__crc32cb`, `__crc32ch`, `__crc32cw`
- All functions take an accumulated `crc: u32` and a data operand of the relevant width, returning the updated checksum.

## Control Flow
- Each wrapper is a direct call into the corresponding LLVM intrinsic, with narrow integer arguments widened to `u32` as needed.
- `#[target_feature(enable = "crc")]` is always present, and ARM builds also require `#[cfg_attr(target_arch = "arm", target_feature(enable = "v8"))]`.
- Tests feed fixed inputs into each checksum round and compare against expected constants.

## Dependencies
- Depends on LLVM CRC intrinsics for both ARM and AArch64.
- Under tests uses `stdarch_test::{assert_instr, simd_test}` and imports the ARM intrinsic namespace.

## Integration Points
- Re-exported by `arm/mod.rs` when building for AArch64 or ARMv7-class targets.
- Shared source for both 32-bit ARM and 64-bit AArch64 CRC support, unlike many other modules that are architecture-specific.

## Risks
- These are raw one-round operations, not full checksum routines; callers must supply the correct initial state and iteration pattern.
- Feature gating is important: invoking these on unsupported hardware would be invalid, so callers must respect target-feature requirements.
- There are no higher-level endian or polynomial abstractions here; the wrapper exposes the hardware primitive directly.

## Test/Build Signals
- Every wrapper has `assert_instr`, confirming lowering to the intended CRC opcode.
- `simd_test(enable = "crc")` provides runtime-gated semantic checks for each width and CRC flavor.
