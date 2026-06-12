# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/barrier/common.rs

## Purpose
This helper defines the `SY` barrier-scope marker for architectures that have dedicated barrier instructions and wires it into the generic ACLE barrier traits.

## Important APIs/Data Structures
- `pub struct SY;` is the type-level marker for full-system scope with read/write ordering.
- `dmb_dsb!(SY);` implements the sealed `Dmb` and `Dsb` traits through the macro defined in `barrier/mod.rs`.
- A manual `impl sealed::Isb for SY` forwards ISB behavior to the shared `isb` intrinsic with `arg::SY`.

## Control Flow
- There is no runtime branching; the marker type simply selects the correct trait implementation.
- `__isb` always emits the full-system ISB argument.

## Dependencies
- Depends on the `dmb_dsb!` macro, `super::isb`, and `super::arg::SY` from the parent barrier module.
- Depends on the sealed traits defined in `acle/mod.rs`.

## Integration Points
- Re-exported by `acle::barrier::mod`, then consumed by callers through `__dmb(SY)`, `__dsb(SY)`, and `__isb(SY)`.
- Forms the base scope that is valid across the widest set of ARM targets with dedicated barrier instructions.

## Risks
- The implementation is tiny, so risk is mostly architectural: if the shared `arg::SY` encoding changes or is wrong, all `SY` barriers become wrong.
- The marker-type API assumes users understand which scope type to pass for the barrier strength they need.

## Test/Build Signals
- There are no local tests here; confidence comes from the shared barrier wrappers and instruction bindings in the parent module.
- The file is intentionally minimal, which suggests it is part of a larger trait-driven barrier design rather than a standalone feature area.
