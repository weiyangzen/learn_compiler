# Research: sources/llvm-project/clang/lib/Driver/SanitizerArgs.cpp

Source group: `group-004899-efd7b1d00586`
Grouped report: `Docs/researches/groups/group-004899-efd7b1d00586_research.md`

## `sources/llvm-project/clang/lib/Driver/SanitizerArgs.cpp`
- Purpose: parses sanitizer-related driver options into a normalized `SanitizerArgs` configuration, validates combinations against toolchain/target constraints, and emits cc1/linker-facing arguments.
- Important symbols/configuration:
  - Global masks encode policy: `NeedsUbsanRt`, `SupportsCoverage`, `NeedsLTO`, `NotAllowedWithTrap`, `CompatibleWithMinimalRuntime`, etc.
  - Parsing helpers: `parseArgValues`, `parseArgCutoffs`, `parseCoverageFeatures`, `parseBinaryMetadataFeatures`, `parseSanitizeArgs`, `parseSanitizeTrapArgs`.
  - Constructor `SanitizerArgs::SanitizerArgs(...)`: main policy engine. It processes enable/disable order, group expansion, incompatibilities, minimal-runtime/trap/recover semantics, toolchain support, offload-device behavior, ignorelists, coverage, metadata, and per-sanitizer suboptions.
  - Emission path: `SanitizerArgs::addArgs` converts normalized state into cc1 flags, `-mllvm` toggles, ignorelist arguments, linker-defaultlib directives, and target-feature requirements.
- Dependencies: sanitizer definitions from `clang/Basic/Sanitizers.h` and `.def`, driver `ToolChain`/`Driver`, target parsers, special-case list parsing, ASan option enums, and many `Options.td`-generated IDs.
- Integration role: central translation layer between user-visible `-fsanitize*` flags and the compiler/runtime/linker behavior needed across host and offload targets.
- Risks:
  - Order-sensitive parsing is intentional; reverse scans and accumulated `AllRemove`/`AllAddedKinds` mean later flags override earlier ones.
  - Policy is spread across many masks and conditionals, making regression risk high when adding new sanitizers or group memberships.
  - Some diagnostics differ between host, offload device, and explicit `-Xarch_device` cases; support bugs can become warning/error mismatches.
  - Coverage and metadata features can be silently disabled when incompatible sanitizer sets are present.
- Study notes: read in layers: base masks, constructor parsing/validation, then `addArgs` emission. The constructor is effectively the sanitizer option semantics spec for the driver.
