# Research: sources/llvm-project/clang/lib/Basic/Targets.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets.cpp`
- Purpose: provides shared macro-definition helpers and the factory that maps a normalized LLVM triple plus target options to a concrete `TargetInfo` subclass.
- Important symbols: `targets::DefineStd`, `defineCPUMacros`, `addCygMingDefines`; `targets::AllocateTarget`; `TargetInfo::CreateTargetInfo`; `TargetInfo::validateOpenCLTarget`.
- Configuration/data: hard-coded architecture/OS/environment dispatch tree covering mainstream host targets, GPUs, SPIR/SPIR-V, WebAssembly, DirectX, OHOS/OpenHOS variants, and OS wrappers like `LinuxTargetInfo<T>`.
- Dependencies: many target subclass headers under `Targets/`, diagnostics, LLVM triple parsing, feature sorting/filtering.
- Integration role: this is the frontend’s target-construction entry point; it validates triple/CPU/tune/ABI/FP-math/features, initializes feature maps, applies target feature handling, and returns a fully configured `TargetInfo`.
- Risks: the factory is large and branchy, so missing triple cases or environment mismatches return `nullptr`; read-only feature filtering mutates `FeaturesAsWritten`; correctness depends on target subclasses implementing `setCPU`, `handleTargetFeatures`, `validateTarget`, and OpenCL hooks consistently.
- Study notes: `AllocateTarget` is architecture-first then OS/environment-specific; `CreateTargetInfo` is the higher-level orchestration layer that turns options into a validated target object after allocation.
