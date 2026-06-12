# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/barrier/mod.rs

## Purpose
This module is the architecture-selection and public API layer for ACLE memory and instruction barriers. It chooses the right implementation strategy for each ARM target and exposes generic `__dmb`, `__dsb`, and `__isb` entry points.

## Important APIs/Data Structures
- Conditional submodules:
  - `cp15` for older targets
  - `common` for shared dedicated-instruction scopes
  - `not_mclass` for non-M-profile extra scopes
  - `v8` for AArch64 read-only scopes
- `dmb_dsb!` macro generates `sealed::Dmb` and `sealed::Dsb` implementations for marker types.
- Public functions:
  - `__dmb<A>(arg: A)`
  - `__dsb<A>(arg: A)`
  - `__isb<A>(arg: A)`
- `arg` submodule defines immediate encodings such as `SY = 15`, `ST = 14`, `LD = 13`, `ISH = 11`, and related scope/access variants.
- Backend bindings:
  - `llvm.aarch64.dmb` / `llvm.arm.dmb`
  - `llvm.aarch64.dsb` / `llvm.arm.dsb`
  - `llvm.aarch64.isb` / `llvm.arm.isb`

## Control Flow
- Compile-time `#[cfg]` selects whether barriers are implemented through CP15 assembly or dedicated LLVM intrinsics.
- Marker types from child modules implement sealed traits, and the public wrappers simply dispatch `arg.__dmb()`, `arg.__dsb()`, or `arg.__isb()`.
- Dedicated-instruction implementations pass one of the `arg::*` immediates to the LLVM intrinsic; CP15 fallback bypasses those immediates entirely.

## Dependencies
- Depends on sealed traits from `acle/mod.rs`.
- Depends on child modules for scope-marker definitions and per-target trait implementations.
- Uses external LLVM intrinsics for dedicated instruction paths.

## Integration Points
- Re-exported wholesale by `acle/mod.rs`, making the marker types and barrier functions part of the ARM ACLE intrinsic surface.
- The marker-type pattern aligns with other ACLE components, especially register access, by using sealed traits to constrain valid arguments.

## Risks
- Correctness depends on the `#[cfg]` matrix matching architectural reality; a wrong feature gate would select the wrong barrier mechanism.
- The `arg` immediate constants are low-level encodings, so mistakes there would affect every dedicated barrier call.
- `__isb` supports only types implementing `Isb`; that is intentional, but it means the public API surface is fragmented across marker modules.

## Test/Build Signals
- No local tests are present, so confidence comes from instruction bindings, type-driven design, and the small size of the wrappers.
- Extensive documentation comments describe memory-ordering intent, signaling that this module is meant to be used directly by low-level synchronization code.
