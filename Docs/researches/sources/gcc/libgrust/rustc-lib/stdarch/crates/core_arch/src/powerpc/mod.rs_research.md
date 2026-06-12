# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/powerpc/mod.rs

## Purpose
This module is the top-level PowerPC intrinsic entry point. It conditionally exposes AltiVec support, unconditionally exposes VSX support, and defines the architecture-level `trap()` intrinsic.

## Important APIs/Data Structures
- `mod altivec;` and `pub use self::altivec::*;` are gated by `#[cfg(target_feature = "altivec")]`.
- `mod vsx;` and `pub use self::vsx::*;` make VSX intrinsics part of the PowerPC public surface.
- `pub unsafe fn trap() -> !` is the only function defined directly in this file.

## Control Flow
- There is almost no runtime control flow here. The main behavior is compile-time composition through `cfg` gates and re-exports.
- `trap()` is a direct wrapper over `crate::intrinsics::abort()`, intended to lower to the PowerPC `TRAP` instruction under testing/codegen expectations.

## Dependencies
- Depends on sibling modules `altivec.rs` and `vsx.rs`.
- Uses `crate::intrinsics::abort()` for `trap()`.
- Test-only dependency is `stdarch_test::assert_instr`.

## Integration Points
- This file is the assembly point that turns the PowerPC submodules into a usable `core_arch::arch::powerpc` API.
- `powerpc64/mod.rs` re-exports this module wholesale, so its contents also shape the 64-bit PowerPC arch surface.

## Risks
- Feature-gated re-exports mean the public API varies with target configuration; code using `altivec` items must compile with the feature enabled.
- `trap()` is always `unsafe` and diverges immediately; misuse is program-terminating by design.

## Test/Build Signals
- `trap()` has an `assert_instr(trap)` annotation for codegen validation.
- There is no local `tests` module; validation is primarily through downstream tests in the re-exported submodules.
