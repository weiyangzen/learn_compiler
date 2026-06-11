# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.h

Source group: `group-004902-506fa827bdf3`
Grouped report: `Docs/researches/groups/group-004902-506fa827bdf3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.h`
- Declares the NVIDIA device toolchain layer: `tools::NVPTX::Assembler`, `FatBinary`, `Linker`, plus `toolchains::NVPTXToolChain` and `CudaToolChain`.
- The tool declarations make the execution model explicit: `ptxas` assembles, `fatbinary` packages CUDA bundles, and `nvlink`-style linking is represented as a distinct tool abstraction.
- `NVPTXToolChain` exposes core device-toolchain policy: no integrated assembler, always cross-compiling, no default PIC/PIE, native LLVM support enabled, profiling disabled, `math_errno` disabled, DWARF version capped at 2, and system GPU arch detection via `getSystemGPUArchs`.
- `CudaInstallationDetector CudaInstallation` is stored directly in `NVPTXToolChain`, showing that CUDA binary/libdevice discovery is foundational even for the generic NVPTX path.
- `CudaToolChain` extends `NVPTXToolChain` with a `HostTC` reference and overrides for target options, denormal defaults, include injection, warning propagation, stdlib delegation, sanitizer tolerance, MSVC version delegation, and tool selection.
- `CudaToolChain::HasNativeLLVMSupport()` returning `false` is an important distinction from bare `NVPTXToolChain`; CUDA uses the host/device split and fatbinary packaging path rather than acting like a standalone native LLVM target.
- Integration role: this header defines the offload toolchain contracts that the driver can select for CUDA/NVPTX actions.
- Study note: the header is useful for policy overview; the operational details live almost entirely in `Cuda.cpp`.
