# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/mod.rs

## Purpose
This is the root ARM intrinsics module. It assembles compiler-specific intrinsics, versioned architecture modules, NEON, CRC, and the full ACLE export surface into one public namespace.

## Important APIs/Data Structures
- Always included submodules:
  - `armclang`
  - `v6`
- Conditional submodules:
  - `v7` for AArch64 or ARMv7
  - `neon` for AArch64, ARMv7, or docs
  - `crc` for AArch64 or ARMv7
- Re-export behavior:
  - re-exports submodule contents directly
  - re-exports `crate::core_arch::acle::*`
- Additional API:
  - `udf() -> !` on `target_arch = "arm"` calls `crate::intrinsics::abort()`
- Test support:
  - exposes `test_support` only under tests on AArch64 or ARMv7-class builds

## Control Flow
- This file has very little runtime logic; most of its behavior is compile-time feature assembly.
- The only executable function here is `udf`, which unconditionally traps by delegating to the compiler intrinsic abort path.
- `#[cfg]` gates determine whether NEON, CRC, and `v7`-level features are visible on a given build.

## Dependencies
- Depends on sibling architecture modules and on the root `acle` module.
- `udf` depends on `crate::intrinsics::abort`.
- Under tests it uses `stdarch_test::assert_instr`.

## Integration Points
- This is the main public aggregation point for ARM intrinsics consumers.
- By re-exporting ACLE directly, it flattens multiple low-level subsystems into the same namespace as versioned ARM and NEON intrinsics.
- It also provides the shared test-support hook used by modules such as AArch64 NEON tests.

## Risks
- Namespace aggregation can hide where an intrinsic actually originates, which matters when debugging target-feature constraints or architecture support.
- The `#[cfg]` surface is broad and mixes AArch64 and AArch32 exports, so incorrect feature assumptions at call sites can be subtle.
- `udf` is a trap primitive and will abort immediately when executed.

## Test/Build Signals
- The module-level docs point to NEON references and the online intrinsic database, indicating this file is the user-facing entry point.
- Conditional `test_support` export is a useful signal that test infrastructure is shared across architecture submodules rather than duplicated.
