# Research: sources/llvm-project/clang/lib/Basic/TargetInfo.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/TargetInfo.cpp`
- Purpose: implements the core target-ABI/data-layout model defaults and shared validation/parsing logic for inline asm constraints, language-option adjustments, and target properties.
- Important symbols: constructor `TargetInfo::TargetInfo`; `adjust`; `initFeatureMap`; `parseTargetAttr`; integer/float type query helpers; asm helpers `isValidGCCRegisterName`, `validateOutputConstraint`, `validateInputConstraint`, `simplifyConstraint`; OpenCL helpers; `Microsoft64BitMinGlobalAlign`.
- Configuration/state: establishes broad default ABI/type widths, alignments, address-space maps, C++ ABI, floating formats, fixed-point properties, allocator alignment assumptions, and feature maps before concrete targets override pieces.
- Dependencies: diagnostics, `LangOptions`, APFloat formats, target parser, address-space enums, inline-asm constraint infrastructure.
- Integration role: base class logic shared by every Clang target; concrete `TargetInfo` subclasses rely on these defaults and override only target-specific behavior.
- Risks: many APIs assume subclass overrides for target-specific semantics (`getDefaultCFBranchLabelScheme` fatally errors by default); `adjust` mutates target properties based on language flags, so consumers must call it in the correct phase; inline-asm validation is intentionally permissive/incremental in some paths and may reject unknown constraints rather than degrade gracefully.
- Study notes: separate the file mentally into three areas: ABI/type defaults, language-option adjustments, and inline-asm/register handling. The OpenCL/HLSL branches materially rewrite default C type layouts.
