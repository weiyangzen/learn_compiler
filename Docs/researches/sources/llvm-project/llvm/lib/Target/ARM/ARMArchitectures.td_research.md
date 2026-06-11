# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMArchitectures.td

Source group: `group-006471-1cb104625987`
Grouped report: `Docs/researches/groups/group-006471-1cb104625987_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMArchitectures.td`
Purpose: declares named ARM architecture/sub-architecture feature bundles as `SubtargetFeature` records for use by the ARM target.

Important symbols/configuration:
- `class Architecture<...> : SubtargetFeature<fname, "ARMArch", aname, ... , features>` standardizes architecture definitions.
- Defines architecture records from `ARMv4` through `ARMv9.7-a`, plus `ARMv8-r`, `ARMv8-m.base`, `ARMv8-m.main`, `ARMv8.1-m.main`.
- Feature bundles encode architectural capability sets such as `HasV7Ops`, `FeatureThumb2`, `FeatureNoARM`, `ModeThumb`, `FeatureNEON`, `FeatureCrypto`, `FeatureRAS`, `FeatureDotProd`, `FeatureLOB`.
- Alias defs map alternative names to base architectures, e.g. `IWMMXT`, `XScale`, `ARMv7k`, `ARMv7s`.

Dependencies:
- Relies on `SubtargetFeature` and on many feature records defined elsewhere, such as `HasV*Ops`, `FeatureDSP`, `FeatureTrustZone`, `FeatureFPARMv8`.

Integration role:
- Supplies the architectural feature presets that later drive subtarget construction, predicate checks, codegen legality, scheduling, and emitted attributes.
- M-class entries explicitly force Thumb-only mode via `FeatureNoARM` + `ModeThumb`.

Risks:
- Architecture aliases can be semantically surprising: e.g. alias defs reuse other architecture defs and may not imply a simple textual mapping.
- Capability drift is possible if newer architecture defs omit/retain features inconsistently.
- Security-related features (`FeatureTrustZone`, `FeatureVirtualization`, `FeatureCrypto`, `FeatureRAS`, `FeatureLOB`) affect downstream ABI and instruction availability.

Study notes:
- Compare families by feature deltas, especially A/R/M-class and v8/v9 transitions.
- Thumb-only behavior is encoded here for M-profile architectures, which matters later in asm emission and register-class selection.
