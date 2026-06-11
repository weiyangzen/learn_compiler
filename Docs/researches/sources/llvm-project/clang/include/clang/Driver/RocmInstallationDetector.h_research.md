# Research: sources/llvm-project/clang/include/clang/Driver/RocmInstallationDetector.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/RocmInstallationDetector.h`
- Purpose: declares ROCm/HIP installation and device-library detection for AMDGPU offloading.
- Important symbols: `DeviceLibABIVersion` converts code object versions to ABI library versions; `RocmInstallationDetector` tracks runtime/library availability, version strings, command-line overrides, install/include/lib/device-lib paths, common bitcode libraries (`OCML`, `OCKL`, `OpenCL`, `AsanRTL`), conditional libraries, ABI-version map, and candidate search directories. APIs include `getCommonBitcodeLibs`, `checkCommonBitcodeLibs`, include-arg injection, runtime/library detection, and numerous path getters.
- Dependencies/integration: used by HIP/OpenMP AMDGPU toolchains; tied to offload kind, GPU arch, sanitizer needs, and code object version policy.
- Risks: many detection branches depend on command-line overrides, SPACK layout conventions, and version/ABI compatibility; library availability affects correctness of emitted device code.
- Study notes: more complex than CUDA detection because it also manages bitcode library composition policy.
