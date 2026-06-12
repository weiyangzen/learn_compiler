# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/registers/v6m.rs

## Purpose
This file declares the ARMv6-M baseline set of system-register marker types and associates them with readable and/or writable access traits using the macros from `registers/mod.rs`.

## Important APIs/Data Structures
- Marker structs:
  - `CONTROL`
  - `EPSR`
  - `IPSR`
  - `MSP`
  - `PRIMASK`
  - `PSP`
  - `xPSR`
- Access patterns:
  - read/write scalar: `CONTROL`, `PRIMASK`
  - read-only scalar: `EPSR`, `IPSR`, `xPSR`
  - read/write pointer-like: `MSP`, `PSP`

## Control Flow
- There is no direct runtime code; the `rsr!`, `wsr!`, `rsrp!`, and `wsrp!` macros expand to the actual `mrs`/`msr` trait implementations.
- The file’s role is declarative: it chooses which access modes each register supports.

## Dependencies
- Depends entirely on the macros defined in `registers/mod.rs`.
- Indirectly depends on the sealed traits from `acle/mod.rs`.

## Integration Points
- Re-exported by `registers/mod.rs` when `target_feature = "mclass"`.
- Supplies the register markers consumed by generic wrappers such as `__rsr` and `__wsrp`.

## Risks
- These registers control execution state and stack pointers, so misuse by callers can destabilize the running environment immediately.
- Modeling `MSP` and `PSP` as `*const u8` is convenient for address traffic but loses type information about actual stack frame layout.

## Test/Build Signals
- No local tests are present.
- The explicit split between readable and writable markers is an important build-time correctness signal for register capabilities.
