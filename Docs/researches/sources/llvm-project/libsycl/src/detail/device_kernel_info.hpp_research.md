# Research: sources/llvm-project/libsycl/src/detail/device_kernel_info.hpp

## Purpose
This header defines `DeviceKernelInfo`, the per-kernel metadata cache used by the program/kernel manager. It records the kernel name, the device image that owns its code, and built liboffload kernel symbols keyed by device handle.

## Important APIs/Data Structures
The class stores `MBuiltKernels`, an `unordered_map<ol_device_handle_t, ol_symbol_handle_t>`, `MName`, and `MDeviceImage`. Public access is limited to construction and `getName`; private helpers `getKernel`, `getDeviceImage`, and `addKernel` are available to `ProgramAndKernelManager` through friendship.

## Control Flow
At registration time, `ProgramAndKernelManager` creates `DeviceKernelInfo` objects for symbols found in SPIR-V offload binaries. At kernel lookup time, the manager first asks `getKernel(Device)` for a cached symbol, then builds and records one with `addKernel` if needed.

## Dependencies
The file depends on libsycl config and `OffloadAPI.h`. It references `DeviceImageManager` without including its declaration locally, relying on inclusion context from `program_manager.hpp`.

## Integration Points
This is an internal bridge between device binary registration and runtime kernel launch preparation. It is owned in `ProgramAndKernelManager::MDeviceKernelInfoMap` and indirectly controls `olGetSymbol` reuse.

## Risks
The `std::string_view` kernel name must outlive the `DeviceKernelInfo`; in this subset that depends on the underlying offload binary metadata staying alive through `DeviceImageManager`. The cache is not internally synchronized, so all mutations must remain protected by `ProgramAndKernelManager`'s mutex.

## Test/Build Signals
No listed test directly launches kernels, so coverage is mainly compile/link signal for registration symbols. Future kernel execution tests should validate cache reuse across repeated submissions and multiple devices.
