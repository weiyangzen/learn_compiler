# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.cpp`
- Purpose: shared AArch64 driver helpers for CPU/tune selection, feature decoding, triple-derived defaults, and bare-metal detection.
- Important symbols/config:
  - `getAArch64TargetCPUByTriple` and `getAArch64TargetTuneCPUByTriple` encode Apple/Darwin-heavy defaults, with exact OS-version gates for iOS/watchOS/xrOS and Apple Silicon tuning.
  - `getAArch64TargetCPU` and `getAArch64TargetTuneCPU` implement precedence among `-mcpu`, `-march`, `-mtune`, native CPU detection, and triple-derived defaults.
  - Feature decoding uses `llvm::AArch64::ExtensionSet` through `DecodeAArch64Features`, `DecodeAArch64Mcpu`, and `getAArch64ArchFeaturesFromMarch/Mcpu`.
  - `getAArch64TargetFeatures` is the main exported routine: it interprets assembler-vs-compiler-vs-multilib mode, validates feature args, applies modifiers like `-mgeneral-regs-only`, `-mcrc`, `-mtp-mode`, SLS hardening, strict alignment, execute-only, fixed/call-saved registers, erratum workarounds, and BTI-return-twice suppression.
  - `isAArch64BareMetal` recognizes only `{aarch64,aarch64_be}-unknown-unknown-elf`.
- Dependencies: driver diagnostics, LLVM AArch64 target parser/host CPU feature APIs, option parsing.
- Integration role: consumed by higher-level toolchains for feature collection and multilib flag derivation; this is the arch-normalization layer beneath target toolchain policy.
- Risks:
  - Logic is highly order- and precedence-sensitive; `-Wa,-march=`, `-march`, `-mcpu`, triple defaults, and `-mtune` interact.
  - Darwin defaults are date/version-sensitive and explicitly encode policy transitions.
  - Many options append raw backend feature strings; mismatches with backend naming would surface late.
- Study notes: treat `getAArch64TargetFeatures` as the single source of truth for AArch64 driver-to-backend feature mapping in this subset.
