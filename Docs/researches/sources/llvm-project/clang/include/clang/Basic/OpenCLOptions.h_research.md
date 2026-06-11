# Research: sources/llvm-project/clang/include/clang/Basic/OpenCLOptions.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenCLOptions.h`
- Implements the frontend’s OpenCL extension/feature support registry and version reasoning.
- Important symbols:
  - Anonymous-namespace version mask enum `OpenCLVersionID` plus `encodeOpenCLVersion` and `isOpenCLVersionContainedInMask`.
  - `OpenCLOptions::OpenCLOptionInfo` stores `WithPragma`, `Avail`, `Core`, `Opt`, `Supported`, `Enabled` and helpers `isCoreIn`, `isOptionalCoreIn`, `isAvailableIn`.
  - Query APIs: `isKnown`, `isAvailableOption`, `isSupported*`, `isWithPragma`, `enable`, `support`, `acceptsPragma`, `disableAll`.
  - Target/diagnostic hooks: `addSupport`, `diagnoseUnsupportedFeatureDependencies`, `diagnoseFeatureExtensionDifferences`.
- Dependencies/configuration:
  - Includes `LangOptions.h`; uses `llvm::StringMap`.
  - Semantics are driven by data from `OpenCLExtensions.def`.
- Integration role:
  - Central gate for whether an OpenCL feature exists, is target-supported, is core, or merely pragma-enabled in the active language version.
  - `areProgramScopeVariablesSupported()` shows how higher-level semantic rules are expressed on top of option availability.
- Risks:
  - Distinguishes “supported” from “enabled”; consumers must choose the right query.
  - Anonymous-namespace helpers in a header mean each translation unit gets its own internal copies.
- Study notes:
  - Read this alongside `LangOptions::getOpenCLCompatibleVersion()` and `OpenCLExtensions.def`.
