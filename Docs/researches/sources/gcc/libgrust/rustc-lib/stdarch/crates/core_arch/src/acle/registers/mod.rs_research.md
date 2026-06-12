# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/registers/mod.rs

## Purpose
This module defines the macro machinery and public wrappers for ACLE system-register access across ARM profiles, covering 32-bit scalar registers, pointer-like registers, and AArch64 64-bit extensions.

## Important APIs/Data Structures
- Macro families:
  - `rsr!` reads a 32-bit register with `mrs`
  - `rsrp!` reads a pointer-valued register with `mrs`
  - `wsr!` writes a 32-bit register with `msr`
  - `wsrp!` writes a pointer-valued register with `msr`
- Conditional child modules:
  - `v6m`
  - `v7m`
  - `aarch32`
- Public generic wrappers:
  - `__rsr`, `__rsr64`, `__rsrp`
  - `__wsr`, `__wsr64`, `__wsrp`

## Control Flow
- The macros emit trait implementations against the sealed register traits defined in `acle/mod.rs`.
- Wrapper functions are zero-cost generic dispatch points: callers pass a marker type, and the wrapper calls the corresponding trait method.
- `__rsr64` and `__wsr64` only exist on AArch64, while the others are shared where marker implementations are available.

## Dependencies
- Depends on `llvm_asm!` for all generated `mrs`/`msr` instructions.
- Depends on the sealed trait definitions from `acle/mod.rs`.
- Child modules provide the actual marker structs that opt into these macros.

## Integration Points
- Re-exported by `acle/mod.rs`, enabling user-facing calls like `__rsr(CONTROL)` or `__wsrp(PSP, ptr)`.
- Serves as the foundational dispatch layer for profile-specific register marker modules.

## Risks
- Register access is inherently low-level and can affect execution state, stack selection, interrupt masking, or fault behavior.
- Pointer-valued reads/writes use raw pointer types without validation.
- The entire implementation relies on inline assembly strings constructed from marker identifiers; a naming mismatch would surface only at compile/codegen time.
- AArch64 64-bit support is declared in the public API here, but the actual marker implementations are outside the listed subset, so this file alone does not show complete coverage.

## Test/Build Signals
- There are no local tests.
- The macro design and sealed trait constraints indicate the authors want a constrained, type-driven API rather than stringly-typed register names at call sites.
