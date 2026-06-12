# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/registers/v7m.rs

## Purpose
This file extends the M-profile register marker set for ARMv7-M by adding priority and fault-mask registers that do not exist in the v6-M baseline.

## Important APIs/Data Structures
- Marker structs:
  - `BASEPRI`
  - `BASEPRI_MAX`
  - `FAULTMASK`
- Access patterns:
  - read/write scalar: `BASEPRI`, `FAULTMASK`
  - write-only scalar: `BASEPRI_MAX`

## Control Flow
- Like the other register marker files, it contains no runtime logic itself.
- Macro expansion determines whether a given marker supports read, write, or both through generated trait impls.

## Dependencies
- Depends on `rsr!` and `wsr!` macros from `registers/mod.rs`.
- Included only when both `target_feature = "v7"` and `target_feature = "mclass"` are enabled.

## Integration Points
- Re-exported through `registers/mod.rs` into the generic ACLE register API.
- Complements the v6-M register set with interrupt-priority masking controls needed by richer M-profile firmware.

## Risks
- These registers directly affect interrupt masking and exception behavior; incorrect writes can create hard-to-debug runtime failures.
- `BASEPRI_MAX` being write-only is important; callers expecting readback semantics cannot get them from this marker set.

## Test/Build Signals
- No local tests.
- The split-out file and tight `#[cfg]` gate reflect careful profile-specific modeling rather than one-size-fits-all register exposure.
