# Research: sources/llvm-project/clang/lib/Basic/Targets/SPIR.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/SPIR.h`
Declares the SPIR/SPIR-V hierarchy, address-space maps, optional host-target type copying, default calling convention behavior, OpenCL option exposure, Vulkan validation, and vendor-specific SPIR-V variants. Key configuration is concentrated in `BaseSPIRTargetInfo`/`BaseSPIRVTargetInfo`: no TLS/VLA, address-space-map mangling, host-type mirroring, `adjust()` rewriting the default address space for SYCL/HIP/CUDA/Intel SPIR-V, and SPIR-V superset rules. Integration role is critical for device-language pointer semantics; biggest risk is that address-space behavior depends both on target kind and active language mode, which is easy to overlook when debugging IR mismatches.
