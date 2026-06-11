# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.h`
- Purpose: declaration header for AArch64 arch helper APIs.
- Important symbols/config:
  - Exposes `getAArch64TargetFeatures`, `getAArch64TargetCPU`, `getAArch64TargetTuneCPU`, and `isAArch64BareMetal`.
  - `ForMultilib` parameter on `getAArch64TargetFeatures` is notable because it lets callers avoid compiler-only features during multilib selection.
- Dependencies: `Driver`, `ArgList`, `Triple`, standard containers.
- Integration role: narrow API boundary used by toolchain code such as generic multilib selection and target triple computation.
- Risks: the API combines validation and feature extraction; callers need to understand side effects like diagnostics emission.
- Study notes: this header is small but central because its functions are reused both for backend feature flags and driver multilib decisions.
