# Research: sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.cpp`
- Purpose: Implements AMDGPU target-info runtime behavior: address-space mapping policy, builtin exposure, macro generation, CPU validation, feature-map initialization, and host/device aux-target coordination.
- Important symbols/config: two `LangASMap` variants (`AMDGPUDefIsGenMap`, `AMDGPUDefIsPrivMap`) control whether default AS maps to flat or private; constructor derives `GPUKind`, `GPUFeatures`, `WavefrontSize`, `CUMode`, bfloat16 availability, and pointer-size model; `getTargetDefines()` emits GPU family and target-ID macros, including per-feature `__amdgcn_feature_*__`.
- Dependencies/integration: depends on `llvm::AMDGPU` target parser helpers (`fillAMDGPUFeatureMap`, arch-name helpers, target-ID helpers); integrates with offloading/HIP compilation via `setAuxTarget()` and `OffloadArchFeatures`.
- Risks: address-space semantics are central and easy to break, especially the `Mesa3D` / OpenCL generic-AS switch and the dummy SYCL mappings; host/aux-target copying intentionally preserves device-only FP limitations, so later type-system changes must respect that split.
- Study notes: follow `initFeatureMap()` and `handleTargetFeatures()` together; the former asks LLVM to derive legal feature sets, while the latter records a smaller front-end-facing subset for macros and behavior.
