# Research: sources/llvm-project/clang/include/clang/Basic/LangOptions.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/LangOptions.h`
- Central frontend configuration surface for language dialect, ABI, sanitizer, FP, module, Objective-C, offloading, visibility, and target-adjacent behavior. `LangOptionsBase` packs many booleans/enums into bitfields; `LangOptions` adds heap-backed state and helper queries.
- Important symbols:
  - Core enums such as `MSVtorDispMode`, `ShaderStage`, `PointerAuthenticationMode`, `ClangABI`, `CoreFoundationABI`, `FPModeKind`, `FPExceptionModeKind`, `ComplexRangeKind`, `GPUDefaultStreamKind`, `TranslationUnitKind`.
  - `LangOptionsBase::CompatibilityKind` documents which options affect AST/module compatibility.
  - Macro-driven storage/accessors via `LangOptions.def`; enum-valued options get generated getters/setters with bit-width assertions.
  - `FPOptions` and `FPOptionsOverride` compact floating-point mode state into integer storage using `FPOptions.def`.
  - `AtomicOptions` mirrors three atomic codegen booleans with enum-based access.
- Dependencies/configuration:
  - Pulls in ABI/runtime/visibility/sanitizer/target headers and LLVM types such as `Triple`, `RoundingMode`, `AllocTokenMode`, `dxbc::RootSignatureVersion`.
  - Depends on `LangOptions.def`, `FPOptions.def`, and `ABIVersions.def` for generated layout.
- Integration role:
  - Used by invocation parsing, parser, semantic analysis, AST/module compatibility checks, and CodeGen feature gating.
  - Helpers like `setLangDefaults`, `resetNonModularOptions`, `getOpenCLVersion*`, `getCLangStd`, and visibility/sign-return-address queries bridge command-line settings into semantic behavior.
- Risks:
  - Bitfield widths and enum values are ABI/serialization sensitive.
  - `ShaderStage` order is explicitly required to stay in sync with LLVM triple environment ordering.
  - Macro-generated fields hide the real storage layout; changes need coordinated updates across serialization and module compatibility logic.
- Study notes:
  - Read this together with `LangOptions.def`, `FPOptions.def`, and implementations of `setLangDefaults`/`resetNonModularOptions`.
  - The many boolean helper methods are the quickest map from raw options to semantic policy.
