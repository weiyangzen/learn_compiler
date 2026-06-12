# Research: sources/llvm-project/libsycl/src/detail/program_manager.hpp

## Purpose
This header declares `ProgramAndKernelManager`, the singleton that tracks registered device images and kernel metadata, and declares the C ABI registration hooks used by offload wrapper objects.

## Important APIs/Data Structures
Public manager APIs are `getInstance`, `registerFatBin`, `unregisterFatBin`, and `getOrCreateKernel`. Internal state includes `MDeviceKernelInfoMap`, `MDeviceImageManagers`, and `MDataCollectionMutex`. The exported hooks are `__sycl_register_lib` and `__sycl_unregister_lib`.

## Control Flow
Static module initialization calls the C hooks, which delegate to the singleton. Runtime kernel execution asks the manager for a kernel handle, and the manager coordinates image/program/kernel caches under the mutex.

## Dependencies
The file includes libsycl config, device binary/image/kernel info headers, LLVM `OffloadBinary`, `OffloadAPI.h`, and standard mutex/unordered_map/vector headers.

## Integration Points
This is the runtime endpoint for compiler-emitted offload metadata. It integrates LLVM offload binary parsing with liboffload program/symbol creation and with `DeviceImpl` device handles.

## Risks
The singleton owns data keyed by `BinaryStart`, so duplicate registration and mismatched unregister inputs are contract-sensitive. All image and kernel data access must remain under `MDataCollectionMutex` because individual caches are not thread-safe.

## Test/Build Signals
The exported hook declarations must match the version script and compiler-generated wrappers. Kernel execution tests would be needed for meaningful runtime validation.
