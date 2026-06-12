# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/barrier/not_mclass.rs

## Purpose
This helper defines barrier scope/access marker types that exist on ARMv7/AArch64 style targets but not on M-class profiles.

## Important APIs/Data Structures
- Marker structs:
  - `ST`
  - `ISH`
  - `ISHST`
  - `NSH`
  - `NSHST`
  - `OSH`
  - `OSHST`
- Each marker uses `dmb_dsb!(Type)` to gain `Dmb` and `Dsb` implementations.

## Control Flow
- There is no runtime behavior in this file; each type participates in compile-time overload selection for `__dmb` and `__dsb`.
- Actual lowering happens in the macro-generated trait methods from the parent barrier module.

## Dependencies
- Depends on the `dmb_dsb!` macro from `barrier/mod.rs`.
- Depends indirectly on `arg::*` constants with matching names, because the macro-generated implementations call `super::dmb(super::arg::$A)` and `super::dsb(super::arg::$A)`.

## Integration Points
- Re-exported by `barrier/mod.rs` when building for AArch64 or ARMv7 non-M-profile targets.
- Lets users express more precise barrier scopes than `SY`, which matters for SMP-aware or shareability-aware code.

## Risks
- The module is simple, so the main risk is mismatch between marker names and encoded immediates in the parent `arg` table.
- These scope names are architecture semantics, so misuse at call sites can create subtle memory-ordering bugs even though the wrapper itself is correct.

## Test/Build Signals
- No local tests.
- The file’s narrow responsibility and macro-only implementation reduce logic risk, but correctness is only indirectly exercised by any consumers.
