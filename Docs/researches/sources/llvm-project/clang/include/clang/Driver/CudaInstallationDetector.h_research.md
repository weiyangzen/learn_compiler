# Research: sources/llvm-project/clang/include/clang/Driver/CudaInstallationDetector.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/CudaInstallationDetector.h`
- Purpose: declares detection of a usable CUDA installation for the driver.
- Important symbols: tracks validity, detected `CudaVersion`, install/bin/libdevice/include paths, `LibDeviceMap`, and per-arch error suppression with `ArchsWithBadVersion`; APIs include `AddCudaIncludeArgs`, `CheckCudaVersionSupportsArch`, `print`, `getLibDeviceFile`, `WarnIfUnsupportedVersion`.
- Dependencies/integration: depends on `Driver`, `Cuda.h`, triples, and driver arg parsing; toolchains call it to populate include paths and validate GPU arch support.
- Risks: version/architecture compatibility is enforced lazily and only once per arch; `version()` folds `NEW` into `PARTIALLY_SUPPORTED`, which is a policy choice callers must understand.
- Study notes: pairs naturally with offloading toolchain logic and library path selection.
