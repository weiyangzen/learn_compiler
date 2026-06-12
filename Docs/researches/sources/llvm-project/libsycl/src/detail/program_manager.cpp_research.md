# Research: sources/llvm-project/libsycl/src/detail/program_manager.cpp

## Purpose
This file implements fat-binary registration, unregistration, image compatibility checks, and lazy liboffload kernel symbol creation for the SYCL runtime.

## Important APIs/Data Structures
Key functions are `checkDeviceImageValidity`, `ProgramAndKernelManager::registerFatBin`, `unregisterFatBin`, `getOrCreateKernel`, and exported C hooks `__sycl_register_lib` and `__sycl_unregister_lib`. It uses `DeviceImageManager`, `DeviceKernelInfo`, and LLVM `OffloadBinary`.

## Control Flow
Registration wraps the binary bytes in a `MemoryBufferRef`, parses offload binaries, validates SYCL/SPIR-V image kind, creates image managers, and records kernel symbols by name. Kernel lookup locks the manager, returns a cached per-device symbol when possible, checks image compatibility, creates or reuses a program, obtains the kernel symbol with `olGetSymbol`, and caches it.

## Dependencies
The file depends on `program_manager.hpp`, SYCL exceptions, `device_impl.hpp`, `offload_utils.hpp`, LLVM offloading utility helpers, LLVM object offload binary support, and liboffload binary/program APIs.

## Integration Points
Compiler-generated wrapper objects call the exported registration hooks during module static initialization and deinitialization. Future submission code uses `getOrCreateKernel` to obtain executable kernel handles.

## Risks
Compatibility is currently hard-coded to SPIR-V64 plus Level Zero before asking liboffload, so CUDA/HIP images are not accepted here. The string-view kernel map depends on offload binary metadata lifetime. Unregistration erases all kernel info for matching symbols, which assumes no active use after module teardown.

## Test/Build Signals
The version script exports the hooks. Listed tests do not launch kernels, so current signal is mainly build/link coverage and any tests that load device images indirectly.
