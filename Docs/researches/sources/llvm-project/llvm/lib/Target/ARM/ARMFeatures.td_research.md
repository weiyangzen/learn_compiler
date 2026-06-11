# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.td

Source group: `group-006475-21a4eff0399c`
Grouped report: `Docs/researches/groups/group-006475-21a4eff0399c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.td`
Purpose: TableGen source defining ARM subtarget features, architecture levels, and implication relationships. This is the declarative source of much of `ARMSubtarget` capability state and target parser feature handling.

Important symbols/configuration:
- `ModeThumb`, `ModeSoftFloat`, `ModeBigEndianInstructions`: mode toggles rather than ISA extensions.
- `class Extension<...>`: shared wrapper around `SubtargetFeature` adding `ArchExtKindSpelling` metadata for target parsing.
- `multiclass VFPver<...>`: generates VFP version variants (`_SP`, `_D16`, `_D16_SP`, full) and their implication graph.
- Feature families include FP/NEON/MVE (`FeatureVFP*`, `FeatureNEON`, `HasMVE*`), crypto (`FeatureAES`, `FeatureSHA2`, `FeatureCrypto`, `FeaturePACBTI`), memory/atomics (`FeatureDB`, `FeatureAcquireRelease`, `FeatureStrictAlign`, `FeatureAtomics32`), codegen tuning (`FeatureFuseAES`, `FeatureAvoidPartialCPSR`, `FeatureLongCalls`, `FeatureNoMovt`), and architecture levels (`HasV4TOps` through `HasV9_7aOps`).
- ABI/codegen-affecting flags are mixed in with ISA flags, e.g. `FeatureReserveR9`, `FeatureAAPCSFrameChain`, `FeatureExecuteOnly`, `FeatureNoNegativeImmediates`.

Dependencies:
- TableGen `SubtargetFeature` machinery.
- Shared ARM/AArch64 target parser backend, noted in comments.
- Later generated code is consumed by ARM subtarget construction, feature parsing, scheduling heuristics, and backend predicates.

Integration role:
- This file is the authoritative feature implication graph for ARM backend behavior.
- It feeds generated subtarget predicates used throughout codegen, including the fast isel file above and machine passes such as the AES erratum workaround.
- Architecture version defs build the cumulative ISA ladder, while tuning features influence instruction selection and scheduling decisions without changing ISA exposure.

Risks:
- The implication graph is dense; accidental omission or over-implication can silently enable/disable backend behavior across many files.
- Some flags are ABI-visible or compatibility-sensitive (`atomics-32`, `reserve-r9`, `aapcs-frame-chain`, `long-calls`), so changes are not merely performance tweaks.
- Comments note architectural subtleties, e.g. `FeatureNEONForFP` requiring denormal-insensitivity and `FeatureNoNegativeImmediates` changing instruction canonicalization behavior.

Study notes:
- Read this as three layers: ISA level (`HasV*Ops`), extension blocks (`Feature*`), and microarchitectural/codegen policy toggles.
- `VFPver` is the main abstraction worth understanding; it avoids duplicating the cross-product of VFP register-count and precision variants.
- The later architecture defs show how ARMv9 levels inherit both prior v9 and equivalent v8.x capability chains.
