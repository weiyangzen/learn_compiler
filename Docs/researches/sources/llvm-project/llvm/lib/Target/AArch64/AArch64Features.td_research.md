# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Features.td

Source group: `group-006400-7e2661b186a0`
Grouped report: `Docs/researches/groups/group-006400-7e2661b186a0_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Features.td`
- Purpose: declarative TableGen description of AArch64 architectural extensions, microarchitecture/codegen feature flags, and named architecture levels (`v8.x`, `v9.x`) used by the backend and target parser.
- Important symbols/configuration:
  - `class Extension`: wraps `SubtargetFeature` with Arm-specific metadata such as `ArchExtKindSpelling`, `ArchFeatureName`, `UserVisibleName`, and optional alias.
  - `class ExtensionWithMArch`: same idea, but enabled as a user-facing `-march`/`-mcpu`/target-attribute modifier by default.
  - `class Architecture64`: defines named architecture levels plus `DefaultExts` distinct from implied backend features.
  - Large families of `def Feature*` records encode FEAT_* mappings, descriptions, and dependency edges via `Implies`.
  - `def HasV*_Ops` records compose architecture generations and default extension sets with `!listconcat` / `!listremove`.
- Dependencies and integration role:
  - Feeds LLVM TableGen generation for subtarget feature bits and Arm target-parser extension metadata.
  - Encodes both architectural capabilities (`FeatureSVE`, `FeatureLSE`, `FeatureMTE`, etc.) and backend heuristics/tuning flags (`FeatureFuseAddress`, `FeatureStrictAlign`, `FeatureAvoidLDAPUR`, register reservation flags, SLS hardening flags).
  - User-visible command-line/attribute spellings are centralized here, including aliases for backward compatibility.
- Notable design points:
  - “Implied features” and `DefaultExts` are intentionally different; architecture levels can imply backend behavior while separately defining which extensions are on by default for parsing/attributes.
  - Some features are special-case backend controls rather than true ISA toggles, e.g. `FeaturePerfMon`, `FeatureAll`, `FeatureExperimentalZeroingPseudos`, mitigation flags, scheduler/fusion hints.
  - Several extension aliases are shorthand bundles, e.g. `FeatureAliasSVE2AES`, `FeatureAliasSVE2SM4`, `FeatureAliasSVE2SHA3`.
- Risks:
  - Misunderstanding `Implies` versus `DefaultExts` can produce incorrect architecture presets.
  - Alias/backward-compatibility fields (`UserVisibleAlias`, overridden `UserVisibleName`) make naming semantics nontrivial.
  - This file mixes ISA modeling with tuning knobs, so consumers must not assume every `SubtargetFeature` corresponds 1:1 with an architectural FEAT bit.
- Study notes:
  - Read top-down: helper classes, per-version extension blocks, “Other Features”, then `Architecture64` definitions.
  - For any specific architecture level, inspect both its `implied_features` list and its `DefaultExts`; both matter, but for different consumers.
  - The comments around `FeatureCrypto`, `FeatureMTE`, `FeaturePerfMon`, and `FeatureAll` highlight the main semantic exceptions.
