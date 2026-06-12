# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/powerpc64/mod.rs

## Purpose
This file is the minimal 64-bit PowerPC arch shim. It documents the ABI reference and re-exports the entire PowerPC intrinsic surface for `powerpc64`.

## Important APIs/Data Structures
- `pub use crate::core_arch::powerpc::*;` is the only operational item.
- There are no local functions, traits, or vector types defined here.

## Control Flow
- There is no runtime control flow. This is purely a module-level re-export layer.
- At compile time it aliases the `powerpc` intrinsic set into the `powerpc64` namespace.

## Dependencies
- Depends entirely on `crate::core_arch::powerpc::*`.
- The doc comment references the 64-bit ELF V2 ABI specification, but no code in this file consumes it directly.

## Integration Points
- Serves as the public bridge from the generic PowerPC intrinsic implementation to the 64-bit PowerPC architecture module.
- Any additions or feature gates in `powerpc/mod.rs`, `altivec.rs`, or `vsx.rs` automatically affect `powerpc64` because this file does not filter them.

## Risks
- Because this is a blanket re-export, any accidental API exposure or behavior change in `powerpc` propagates immediately to `powerpc64`.
- There is no 64-bit-specific validation or adaptation here; all width-specific correctness is delegated to the underlying modules.

## Test/Build Signals
- No local tests or `assert_instr` markers are present.
- Build behavior is effectively determined by whether the underlying `powerpc` module and target features compile for `powerpc64`.
