# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/mod.rs

## Purpose
This is the root module for ARM C Language Extensions support in `core_arch`. It documents the target-feature model, conditionally assembles the ACLE submodules, and defines the sealed traits that constrain valid marker types for barriers and system-register access.

## Important APIs/Data Structures
- Re-exported submodules:
  - `barrier`
  - `hints`
  - `registers`
  - `ex`
  - conditional `dsp`
  - conditional `sat`
  - conditional `simd32`
- `sealed` traits define the internal contracts used by public generic wrappers:
  - barrier traits: `Dmb`, `Dsb`, `Isb`
  - register traits: `Rsr`, `Rsr64`, `Rsrp`, `Wsr`, `Wsr64`, `Wsrp`

## Control Flow
- The module itself contains almost no runtime logic.
- Compile-time `#[cfg]` expressions choose which ACLE families are available for a target:
  - `dsp` uses a custom workaround around LLVM's `+dsp` feature behavior
  - `sat` is enabled for AArch32 `v6`
  - `simd32` is enabled for non-AArch64 A/R profile `v6+` and M-profile `dsp`
- The sealed traits force callers through the public wrapper APIs in child modules instead of implementing arbitrary marker types externally.

## Dependencies
- Child modules depend on these sealed traits for type-safe dispatch.
- The extensive module-level comments encode assumptions about LLVM feature inclusion relationships, which guide the `#[cfg]` design.

## Integration Points
- Re-exported by `arm/mod.rs`, so ACLE effectively becomes part of the public ARM intrinsics surface.
- Acts as the coordination point for barrier markers, exclusive-memory primitives, system registers, DSP intrinsics, and SIMD32 operations.

## Risks
- The biggest risk is the correctness of the `#[cfg]` logic. The comments explicitly note mismatches between ACLE specification language and LLVM feature modeling, especially around `+dsp`.
- Because the sealed trait system is central to several child modules, any expansion of supported register or barrier types must stay consistent with this internal contract.
- `sat.rs` is conditionally exported despite being only a placeholder, which can create an API surface that looks fuller than its implementation.

## Test/Build Signals
- The module is richly documented with representative targets and feature-subset relationships, indicating that conditional compilation correctness is a primary concern.
- There are no local tests, but the child modules provide most of the direct codegen and semantic coverage.
