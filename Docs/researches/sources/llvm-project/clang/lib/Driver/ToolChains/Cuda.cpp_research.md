# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.cpp

Source group: `group-004902-506fa827bdf3`
Grouped report: `Docs/researches/groups/group-004902-506fa827bdf3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.cpp`
- Implements both CUDA installation detection and NVIDIA device toolchains/jobs. It covers host-side CUDA discovery, NVPTX assembly/link/fatbinary construction, debug-info policy, GPU architecture detection, and CUDA/OpenMP device runtime injection.
- `CudaInstallationDetector` is a filesystem-driven probe. It searches candidate install roots from explicit `--cuda-path`, Windows default install locations, `ptxas` discovery, `/usr/local/cuda*`, and Debian-specific `/usr/lib/cuda`. Validation checks `bin`, `include`, and optionally `nvvm/libdevice`.
- CUDA version detection is text-based: `parseCudaHFile` scans `cuda.h` for `#define CUDA_VERSION`, `getCudaVersion` maps raw integers to `CudaVersion` enum buckets, and fallback heuristics distinguish old CUDA 7-era layouts from newer libdevice layouts.
- `LibDeviceMap` construction is version-sensitive. CUDA 9+ uses a single `libdevice.10.bc`; older versions map `compute_*` filenames onto multiple `sm_*` targets to mimic NVCC behavior.
- Device debug behavior is centralized in `mustEmitDebugInfo`: it decides between no device debug, line directives only, or host-equivalent debug info based on `-g*`, optimization, and `--cuda-noopt-device-debug`.
- `NVPTX::Assembler::ConstructJob` invokes `ptxas`, derives the GPU arch from the offload action or `-march`, maps host `-O` flags into `ptxas` levels, handles device debug restrictions, forwards `-Xcuda-ptxas`, and chooses relocatable mode based on CUDA/OpenMP offloading mode.
- `NVPTX::FatBinary::ConstructJob` stitches PTX/ELF device outputs into a fatbinary, with conditional PTX inclusion controlled by `--cuda-include-ptx` / `--no-cuda-include-ptx`.
- `NVPTX::Linker::ConstructJob` uses `clang-nvlink-wrapper`, not raw `nvlink`, and layers in library search paths, linker inputs, LTO options, PTX target features, profile/sanitizer runtime libs, and optional stdlib/startfiles.
- `NVPTXToolChain` is the standalone device toolchain. It is cross-compiling, non-PIC, non-profiling, always external-assembler-based, DWARF2-only, and able to discover system GPU archs via `nvptx-arch` when `-march=native` is used.
- `CudaToolChain` wraps `NVPTXToolChain` but delegates many policies to the host toolchain (`HostTC`): warning options, stdlib type, includes, MSVC version. It adds CUDA-specific CC1 flags, libdevice bitcode, optional OpenMP device RTL, CUDA include wrappers, and device denormal-mode policy.
- Risks: install discovery is heuristic and environment-dependent; version-to-PTX mapping must track CUDA releases; libdevice naming rules and debug-mode behavior are easy regression points; many flows depend on offload mode and whether LTO/new offload driver are enabled.
- Study note: the most important control paths are `CudaInstallationDetector` construction, `mustEmitDebugInfo`, `NVPTX::Assembler::ConstructJob`, `NVPTXToolChain::TranslateArgs`, and `CudaToolChain::addClangTargetOptions`.
