# Research: sources/llvm-project/libc/src/__support/GPU/CMakeLists.txt

## Purpose
Defines GPU-only support libraries for GPU utilities, fixed buffers, and the GPU allocator.

## Important APIs/Data Structures
Targets are `utils`, `fixedbuffer`, and `allocator`. The build file returns immediately when `LIBC_TARGET_OS_IS_GPU` is not set.

## Control Flow
CMake gates all targets behind the GPU OS check, then adds two header libraries and one allocator object library with RPC, atomic, bit, new, utility, and fixedbuffer dependencies.

## Dependencies
Dependencies include stdint proxy, common macros, RPC client, libc atomics/bit/new, and local `.utils`/`.fixedbuffer` targets.

## Integration Points
GPU malloc/free/realloc/aligned allocation paths depend on these support targets when building libc for GPU devices.

## Risks
No non-GPU fallback targets are created. The allocator target assumes RPC and GPU intrinsic support are available in the GPU build configuration.

## Test/Build Signals
Build should verify these targets exist only under GPU OS configurations and that allocator dependencies resolve in device builds.
